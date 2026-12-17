# Interview Workflow — HireRight Bilingual AI Voice Interviewer

> End-to-end flow of one interview call: greeting → metadata → technical round → special scenarios → closing → post-call extraction.

---

## 1. Phase Overview

```mermaid
flowchart TD
    A[📞 Call starts<br/>Speak-first ON] --> B[Phase 1 — Greeting]
    B --> C[Phase 2 — Metadata / Admin]
    C --> D[Phase 3 — Technical Interview<br/>3–5 questions]
    D --> E{Edge case?}
    E -->|Interruption / busy / not interested| F[Phase 4 — Special Scenarios]
    F -->|Resume| D
    F -->|Terminate| G[Phase 5 — Closing]
    E -->|Budget met| G
    G --> H[📞 Call ends]
    H --> I[Post-Call Extraction<br/>11 fields → GPT-6 Luna]
    I --> J[📊 HR evaluation report]
```

---

## 2. Phase 1 — Greeting (first 30 seconds)

**Goal:** Identify the agent as HireRight's HR team, get the candidate talking, establish language.

| Step | Behavior |
|------|----------|
| 1 | Agent speaks first: professional, friendly, confident greeting |
| 2 | States: HR team at HireRight, Junior SDE round 2, 10 min, need questions read verbatim |
| 3 | Asks name + confirms language preference (Hindi / English / Hinglish) |
| 4 | Detects candidate language within 30s and matches it silently — never announces the switch |
| 5 | Never reveals technical internals (LLM name, token, audio, WebSocket, API) |

**Language rule (prompt-encoded):**
- Hindi → reply Hindi
- English → reply English
- Hinglish → match Hinglish style

---

## 3. Phase 2 — Metadata / Admin

**Goal:** Complete missing candidate data before technical questions.

**Collected fields:** full name, mobile number, current location, graduation year, highest education, tech stack, experience, notice period.

**Logic:**
1. If metadata known → read back + confirm only (no re-asking).
2. Ask **only** missing fields; most urgent first.
3. **Notice period** is always collected, even if other metadata exists.
4. Metadata check happens *before* technical questions and again after the technical phase.
5. If transcript lacks a field → fallback question (not a placeholder).

---

## 4. Phase 3 — Technical Interview

**Goal:** 3–5 technical questions in the candidate's language, adapted to experience, with follow-ups.

| Rule | Detail |
|------|--------|
| Question count | 3–5 total (2–3 for <1 yr, 3–4 for 1–3 yrs, 4–5 for 3+ yrs) |
| Pacing | One question at a time; wait for complete answer |
| Content | Arrays vs Linked Lists, load balancing, recursion/trade-offs, hash maps/collisions, data structures, algorithms, system design, coding |
| Adaptation | Match depth to experience; skip basics for senior candidates |
| Follow-ups | Every answer gets ≥1 follow-up — explanations may be surface-level |
| Difficulty | Mostly easy/medium; at most one harder question for senior |
| Warm-up | Begin with easy/medium questions |
| Hinglish | Technical terms stay English (SDE); conversation in Hinglish |
| Answers given | Acknowledge + move to next question; no notes-taking as missing info |

**Observed in real tests (honest reporting):**
- Hindi test (~7m35s): 3 questions — Arrays vs Linked Lists, Load Balancer, Recursion drawbacks.
- English test (~6m): 2 questions — Arrays vs Linked Lists, Hash Maps/collisions. Candidate ended the call early → disposition `dropped`. Never presented as a completed interview.

---

## 5. Phase 4 — Special Scenarios (state machine)

```mermaid
stateDiagram-v2
    [*] --> IntQuestion
    IntQuestion --> EdgeState: any non-technical reply
    EdgeState --> Busy: "I'm busy right now"
    EdgeState --> NotInterested: "I'm not interested"
    EdgeState --> WrongNumber: "You have the wrong number"
    EdgeState --> Resume: actual answer / go back to interview
    Busy --> CloseMeeting: propose alternative time<br/>AND/OR calendar link
    Busy --> EndCall: if candidate insists
    NotInterested --> EndCall: accept politely
    WrongNumber --> EndCall: brief apology
    Resume --> IntQuestion: continue from question bank
    CloseMeeting --> [*]
    EndCall --> [*]: no pressure, no prolonged conversation
```

| State | Behavior |
|-------|----------|
| **Interruption** | Candidate can barge in (0.4 s / 3 words); agent stops and listens |
| **Busy** | Offer reschedule ± calendar link; accept "later" honestly; no fake confirmation |
| **Not interested** | Accept politely, no pressure, thank them, end |
| **Wrong number** | Brief apology, no further questions, end |
| **Resume** | Return to the next *unasked* question — never restart from question 1 |

---

## 6. Phase 5 — Closing

**Goal:** Warm, honest sign-off in the candidate's language.

| Rule | Detail |
|------|--------|
| No promises | Never guarantee job/round selection; no follow-up claims |
| No vague dispositions | Do not read `interview_disposition` reasons as facts |
| No fake details | No invented contact person, date, venue, time |
| Calendar | Only send link if candidate accepted and slot exists — otherwise describe the process |
| Sign-off | "Best of luck — speak with the team soon", professional & warm |
| `end_call_msg` | Dual array: English message + Hindi message |

---

## 7. Post-Call Extraction

```mermaid
sequenceDiagram
    participant Call as Call ends
    participant T as Transcript
    participant E as GPT-6 Luna
    participant S as 11-field JSON
    participant HR as HR

    Call->>T: Full transcript + metadata
    T->>E: Extraction prompt + schema
    Note over E: Never invents; empty metadata<br/>→ fallback questions<br/>hr_summary only from evidence
    E->>S: Structured JSON
    S->>HR: Evaluation-ready report
```

**Fields:** `candidate_name`, `location`, `contact_details`, `notice_period`, `current_ctc`, `expected_ctc`, `total_experience`, `tech_stack_summary`, `strengths`, `areas_for_improvement`, `hr_summary`.

**Model:** `gpt-6-luna` primary (long transcripts + agent-only turns), `gpt-5.4-nano` fallback for short inputs, `DEFAULT_VALUES` for 1–10 s / agent-only turns.

---

## 8. Interruptions & Turn-Taking (cross-cutting)

| Parameter | Value | Effect |
|-----------|-------|--------|
| `endpointing_delay` | 0.3–5 s | Static → dynamic as conversation flows |
| `interrupt_speech_duration` | 0.4 s | Fast barge-in |
| `interrupt_min_words` | 3 | Avoids noise-triggered interruptions |
| `interrupt_sensitivity` | `medium` | Candidate has a fair chance to interrupt |
| Silence prompts | `dynamic` (2 count, 8 s) | Nudge in same language if candidate stalls |
| Speak-first | On | Agent opens the call |

---

*Related: [architecture.md](architecture.md) · [technical-decisions.md](technical-decisions.md) · [../test-cases/bilingual-testing.md](../test-cases/bilingual-testing.md)*
