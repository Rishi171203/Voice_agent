# Architecture — HireRight Bilingual AI Voice Interviewer

> This document describes the full technical architecture of the configured CallKaro agent: components, data flow, provider fallbacks, and the post-call extraction pipeline.

---

## 1. High-Level Architecture

The solution is a **configured CallKaro voice agent** (not a custom platform). CallKaro orchestrates the real-time voice pipeline; this project contributes the configuration, prompt design, model/provider selection, and extraction schema.

```mermaid
flowchart LR
    subgraph Client
        C[🎤 Candidate<br/>Phone / Browser Demo]
    end

    subgraph CallKaro Platform
        VAD[VAD / Endpointing<br/>Interruption Handling]
        STT[Speech-to-Text<br/>Soniox primary → Sarvam fallback]
        LLM[Conversation LLM<br/>Arjuna 2.5 → GPT-5.4 Nano fallback]
        TTS[Text-to-Speech<br/>ElevenLabs Daksh → Sarvam Amit fallback]
        PC[Post-Call Extraction<br/>GPT-6 Luna → GPT-5.4 Nano]
        STORE[Call Transcript<br/>+ Metadata]
    end

    C --> VAD --> STT --> LLM --> TTS --> C
    LLM --> STORE --> PC --> HR[📊 HR Evaluation]
    LLM -.fallback.-> LLM2[GPT-5.4 Nano]
    LLM2 --> TTS
    STT -.fallback.-> STT2[Sarvam saaras:v3]
    STT2 --> LLM
    TTS -.fallback.-> TTS2[Sarvam bulbul:v3]
```

---

## 2. Component Details

### 2.1 Speech-to-Text (STT)

| Property | Primary | Fallback |
|----------|---------|----------|
| Provider | **Soniox** | **Sarvam** |
| Model | Soniox real-time | `saaras:v3` |
| Languages | `["hi", "en"]` (simultaneous) | `hi-IN`, `codemix` mode |
| Keyword boosting | ✅ 14 domain keywords | ✅ 8 domain keywords |
| Multi-transcriber | Disabled — fallback mode, not simultaneous | — |

**Keyword list (boosted):** `HireRight`, `SDE`, `software engineer`, `software developer`, `round 2`, `notice period`, `graduation`, `college`, `data structures`, `algorithms`, `system design`, `coding`, `programming`, `technical interview`.

### 2.2 Conversation LLM

| Property | Primary | Fallback |
|----------|---------|----------|
| Model | **CallKaro `arjuna-2.5`** | **OpenAI `gpt-5.4-nano`** |
| Temperature | `3` (high — conversational naturalness) | same config |
| Caching | `response` caching strategy | — |
| Persona | "Arjun", male, professional & friendly | inherited |

### 2.3 Text-to-Speech (TTS)

| Property | Primary | Fallback |
|----------|---------|----------|
| Provider | **ElevenLabs** | **Sarvam** |
| Model | `eleven_v4_turbo` (multilingual) | `bulbul:v3` |
| Voice | **Daksh** (`Z55vjGJIfg7PlYv2c1k6`) | **Amit** (`amit`, `hi-IN`) |
| Category | Professional | — |
| Stability / Similarity / Style | 0.5 / 1.0 / 0.5 | — |
| Speed / Pitch / Volume | 0 (default) / — / 1.0 | 1.0 / 0.5 |

**Why a single voice?** CallKaro's schema exposes one `voice_configuration` — there is no per-language voice field. `language_switching: true` switches *language*, not *voice*. The ElevenLabs multilingual model handles both Hindi and English in one voice; this is documented as a technical decision in `docs/technical-decisions.md`.

### 2.4 Post-Call Extraction

| Property | Primary | Fallback |
|----------|---------|----------|
| Model | **`gpt-6-luna`** | **`gpt-5.4-nano`** |
| Strategy (11–60s+) | `gpt-6-luna` | `gpt-5.4-nano` |
| Strategy (1–10s / agent-only turns) | `DEFAULT_VALUES` | `DEFAULT_VALUES` |

Extracts **11 structured fields** (see README §Post-Call Extraction Fields).

---

## 3. Data Flow (One Interview Turn)

```mermaid
sequenceDiagram
    participant C as Candidate
    participant V as VAD
    participant S as Soniox STT
    participant L as Arjuna 2.5
    participant T as ElevenLabs Daksh

    C->>V: Speech (Hindi/English/Hinglish)
    V->>S: Endpoint detected (silence 555ms, min 3 words to interrupt)
    S->>L: Transcript + detected language
    Note over L: Apply: language match,<br/>one-question rule,<br/>follow-up rule,<br/>guardrails, metadata check
    L->>T: Response text (in candidate's language)
    T->>C: Voice output
    Note over C,V: Candidate may interrupt<br/>(interrupt_speech_duration 0.4s)
```

---

## 4. Language Handling

| Layer | Mechanism |
|-------|-----------|
| Default language | `hi` (`default_language`, `silence_language`) |
| Switching | `language_switching: true` — `language_switch_min_words: 3` |
| Prompt rule | Detect & match within 30s; Hinglish → match Hinglish style; never announce the switch |
| Silence prompts | Generated "in the same language" of the last response |
| Closing messages | Dual `end_call_msg` array: English + Hindi |
| STT | Soniox simultaneous `hi`+`en`; Sarvam fallback in `codemix` mode |

---

## 5. Conversation State Machine

```mermaid
stateDiagram-v2
    [*] --> Greeting
    Greeting --> Metadata: language preference confirmed
    Metadata --> Technical: known fields confirmed,<br/>missing fields asked,<br/>notice period collected
    Technical --> Technical: next question<br/>(3–5 total, 1 at a time,<br/>≥1 follow-up each)
    Technical --> SpecialScenario: interruption / edge case
    SpecialScenario --> Technical: resume interview
    SpecialScenario --> Closing: busy / not interested / wrong number
    Technical --> Closing: question budget met
    Closing --> [*]: no promises,<br/>warm sign-off in candidate's language
    Closing --> PostCall: call ends
    PostCall --> [*]: 11 fields extracted
```

---

## 6. VAD & Interruption Configuration

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `silence` | 555 ms | Endpointing threshold |
| `threshold` | 4 | VAD sensitivity |
| `prefix_padding_ms` | 206 | Speech-start padding |
| `min_speech_duration` | 0.05 s | Minimum speech to register |
| `interrupt_speech_duration` | 0.4 s | Barge-in trigger |
| `interrupt_min_words` | 3 | Min words to count as interruption |
| `manual_interruption` | true | Explicit interrupt support (`1.1s`) |
| `max_buffered_speech` | 10 | Buffer cap |
| `endpointing_delay` | 0.3–5 s | Dynamic range |
| `preemptive_synthesis` | true | Lower first-response latency |
| Silence mode | `dynamic` (count 2, wait 8s) | Prompt candidate if silent |

---

## 7. Audio / Call Settings

| Setting | Value |
|---------|-------|
| Time limit | 600 s (10 min) |
| Background noise suppression | On (`aicoustics`, strength 0.8) |
| BG noise filter | On (volume 0.2) |
| Speak-first | Enabled (agent speaks first, interruption allowed) |
| Initial pause (in/out) | 1 s |
| Hold-disconnect timeout | 30 s |

---

## 8. Constraints & Design Notes

1. **No custom backend.** Everything runs on CallKaro; this repo documents configuration + engineering decisions.
2. **No per-language TTS.** Schema limitation → solved with multilingual ElevenLabs voice (see technical-decisions).
3. **Multitranscriber simultaneous mode disabled** — Soniox primary with Sarvam as *fallback*, not parallel.
4. **No phone numbers configured.** Tested via public demo link only.
5. **Post-call only extracts, never invents.** `hr_summary` explicitly requires conversation evidence; empty metadata → fallback questions, not placeholder reads.

---

*Related: [workflow.md](workflow.md) · [technical-decisions.md](technical-decisions.md) · [../README.md](../README.md)*
