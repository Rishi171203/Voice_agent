# Technical Decisions

> Key configuration decisions for the **HireRight SDE Interviewer** CallKaro agent (`6b23c54887c02f5655d917bc`), including platform constraints, tradeoffs, and the rationale behind the final setup.

This document describes the agent as a **configured CallKaro solution** (no custom backend/platform code). All values below are taken from the verified agent configuration (v1 commit `6b23dbc4501228e5613d9b6f`, "Switch to Eleven Labs multilingual voice for Hindi+English support").

---

## 1. Voice Selection

### Platform constraint (confirmed)

The CallKaro schema exposes only a single `voice_configuration` object and a single `secondary_voice_configuration` object. There is **no language-dependent voice selection** (no per-language voice routing). The secondary voice is intended as a **different-provider fallback**, not a language-specific voice. The agent's `language_switching: true` setting controls language handling in conversation, but it does **not** switch the active TTS voice.

Because of this, a bilingual (Hindi + English/Hinglish) agent cannot be implemented by assigning one voice for Hindi and another for English inside the same agent configuration.

### Decision

| Role | Provider | Voice | Key settings | Why |
|---|---|---|---|---|
| Primary | Eleven Labs | Daksh (`voice_id: Z55vjGJIfg7PlYv2c1k6`) | `eleven_multilingual_v2` / turbo multilingual model, `voice_language: hi`, stability 0.5, similarity 1, style 0.5 | Multilingual voice can speak Hindi, English, and Hinglish naturally under one configuration; resolves the single-voice schema limitation |
| Secondary (fallback) | Sarvam | amit (`hi-IN`, `bulbul:v3`) | Provider fallback | Different provider for resilience if primary TTS fails; not a language switch |

### Notes
- Voice IDs/names/models must be resolved from the live CallKaro voice catalogue (never invented). The Daksh selection was verified via `ck voices` and applied via `ck agents update`.
- `voice_language` format is model/provider-dependent; the configured value is `hi` for the primary multilingual voice.
- A true "Hindi voice when speaking Hindi, English voice when speaking English" behavior would require platform-level per-language voice routing, which is outside the current CallKaro agent schema.

---

## 2. Transcription (STT)

| Role | Provider | Model/Language | Why |
|---|---|---|---|
| Primary | Soniox | `hi`, `en` | Supports the required Hindi + English recognition for bilingual interviews |
| Secondary (fallback) | Sarvam | `saaras:v3` | Fallback transcriber for resilience |

- **Multitranscriber simultaneous mode:** disabled. Secondary transcriber is configured as fallback, not as a parallel simultaneous stream.
- **Keyword boosting:** configured to improve recognition of interview/domain terms.
  - Soniox (14 keywords): `HireRight`, `array`, `linked list`, `hash map`, `API`, `SQL`, `recursion`, `OOP`, `debugging`, `load balancer`, `latency`, `throughput`, `Python`, `JavaScript`
  - Sarvam fallback (8 keywords): `HireRight`, `array`, `linked list`, `hash map`, `API`, `SQL`, `recursion`, `debugging`

**Tradeoff:** simultaneous multitranscriber mode could improve robustness but adds complexity/cost; fallback mode was chosen for predictable behavior.

---

## 3. LLM / Conversation Brain

| Role | Model | Settings | Why |
|---|---|---|---|
| Primary | CallKaro Arjuna 2.5 | temperature `3` | Primary reasoning/conversation model for interview flow |
| Secondary (fallback) | GPT-5.4 Nano | fallback | Lower-cost/fallback model if primary is unavailable |

**Tradeoff:** higher temperature gives more natural conversational phrasing but requires strong prompt constraints (no hallucinated facts, no internal disclosures, one question at a time) to keep interview behavior controlled.

---

## 4. Post-Call Extraction

| Role | Model | Why |
|---|---|---|
| Primary | GPT-6 Luna | Structured extraction from transcript into HR-relevant fields |
| Secondary (fallback) | GPT-5.4 Nano | Fallback extraction model |

**Extracted fields (11):** `candidate_name`, `location`, `contact_details`, `notice_period`, `current_ctc`, `expected_ctc`, `total_experience`, `tech_stack_summary`, `strengths`, `areas_for_improvement`, `hr_summary`.

**Decision:** keep extraction schema fixed and HR-oriented so demo/test outputs map directly to the assignment's required data points.

---

## 5. VAD / Turn-Taking

| Setting | Value | Rationale |
|---|---:|---|
| `silence_wait_ms` | 555 | Balanced pause detection for interview answers without cutting off mid-thought too aggressively |
| `vad_threshold` | 4 | Moderate voice-activity sensitivity for typical phone/demo audio |
| `interrupt_speech_duration` | 0.4s | Allows natural interruption handling while avoiding false triggers |
| `interrupt_min_words` | 3 | Reduces accidental interruptions from noise/short utterances |
| `silence_timeout` | 30s | Gives candidate time to think before a nudge |
| `silence_mode` | dynamic (`count: 2`, `wait: 8s`) | Progressive nudges, then graceful close after repeated silence |
| `speak_first` | true | Agent opens the call immediately with the scripted greeting |
| `agent_time_limit` | 600s | Caps interview length to a focused 10-minute session |

**Tradeoff:** shorter silence thresholds make the agent snappier but risk interrupting candidates; the chosen values favor a patient interviewer.

---

## 6. Conversation / Persona Decisions

- **Persona:** "Arjun", male, professional warm SDE interviewer from HireRight.
- **Language behavior:** silent language detection; reply in Hindi/English/Hinglish to match candidate; do not announce detection or mention models/providers/prompts.
- **Interview structure:** greeting -> metadata collection (including notice period) -> 3-5 technical questions (experience-based) -> wrap-up.
- **Technical rule:** at least one follow-up per answer; explain briefly when candidate gives a wrong/"I don't know" answer, then move on.
- **Data integrity:** never invent candidate details; mark unknown as `not provided`.

---

## 7. Known Limitations / Non-Goals

- No per-language TTS voice switching (platform schema limitation; mitigated with multilingual primary voice).
- No custom backend code, database, or telephony integration was built; this is a CallKaro-configured agent.
- Real call testing was limited to demo-link/manual tests already performed (no new credit-spending calls).
- QA scenario workbook includes assumed scenarios for coverage; only the two recorded/manual demo tests are claimed as executed.
- Agent was intentionally left **unpublished** per assignment instructions.