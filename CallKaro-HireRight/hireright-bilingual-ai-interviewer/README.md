# HireRight Bilingual AI Interviewer (Arjun)

![Status](https://img.shields.io/badge/status-complete-brightgreen)
![Platform](https://img.shields.io/badge/platform-CallKaro-blue)
![Languages](https://img.shields.io/badge/languages-Hindi%20%7C%20English%20%7C%20Hinglish-orange)
![Voice](https://img.shields.io/badge/voice-ElevenLabs%20%7C%20Sarvam-purple)
![STT](https://img.shields.io/badge/STT-Soniox%20%7C%20Sarvam-teal)
![LLM](https://img.shields.io/badge/LLM-Arjuna%202.5%20%7C%20GPT--5.4%20Nano%20%7C%20GPT--6%20Luna-red)

> A configured **CallKaro** voice-agent solution for first-round Software Development Engineer (SDE) screening. The agent ("Arjun") conducts a structured 10-minute bilingual interview (Hindi / English / Hinglish), collects candidate metadata, asks 3-5 adaptive technical questions, and produces a post-call HR summary.

---

## Project Overview

This repository packages the completed CallKaro HireRight SDE Interviewer assignment as a local portfolio artifact (documentation, test cases, and demo evidence). It describes the agent as it was configured in CallKaro — not as a custom-built telephony/LLM platform.

**Core capabilities:**
- Bilingual interview flow (Hindi, English, Hinglish) with silent language matching
- Structured metadata collection (name, location, contact, notice period, CTC, expected CTC, experience, tech stack)
- Adaptive SDE technical screening (3-5 questions based on experience)
- At least one follow-up per answered technical question
- Graceful handling of silence, interruptions, confusion, and early exits
- Post-call structured extraction for HR handoff

## Problem Statement

Build a voice AI interviewer for HireRight that can run a first-round SDE interview in Hindi and English.

**Key requirements addressed:**
- **Bilingual conversation:** candidate can speak Hindi, English, or Hinglish; agent responds in the same language mode.
- **Metadata capture:** collects required candidate details, including notice period.
- **Technical assessment:** asks relevant SDE questions with follow-ups and brief correction when needed.
- **Professional closing:** ends with a clear next-step message.
- **Structured output:** post-call extraction captures HR-ready fields.

## Live Demo (CallKaro)

- **Demo link:** https://callkaro.ai/demo/6b23c54887c02f5655d917bc
- Use this link to try the configured agent in Hindi or English.
- No API keys, phone numbers, or candidate PII are stored in this repository.

## Demo Recordings

| Language | File | Duration | Outcome | Notes |
|---|---|---:|---|---|
| Hindi | [`demo/hindi-demo.mp4`](demo/hindi-demo.mp4) | ~7m 35s | Completed | 3 questions (Arrays vs Linked Lists, Load Balancer, Recursion drawbacks), Communication: Excellent |
| English | [`demo/english-demo.mp4`](demo/english-demo.mp4) | ~6m | Dropped | 2 questions (Arrays vs Linked Lists, Hash Maps/collisions), Communication: Good; candidate ended early |

> Recordings are preserved in original MP4 format (no conversion/compression).

## Architecture

```mermaid
flowchart LR
    subgraph Candidate
        U[Candidate voice<br/>Hindi / English / Hinglish]
    end

    subgraph CallKaro Platform
        STT[Primary STT<br/>Soniox hi+en]
        STT2[Fallback STT<br/>Sarvam saaras:v3]
        BRAIN[Conversation + Interview Logic<br/>Primary LLM: Arjuna 2.5<br/>Fallback: GPT-5.4 Nano]
        TTS[Primary Voice<br/>ElevenLabs Daksh multilingual]
        TTS2[Fallback Voice<br/>Sarvam amit hi-IN]
        EX[Post-call Extraction<br/>Primary: GPT-6 Luna<br/>Fallback: GPT-5.4 Nano]
    end

    subgraph HR Output
        SUM[Structured HR Summary<br/>11 fields]
    end

    U --> STT
    STT -. fallback .-> STT2
    STT --> BRAIN
    STT2 --> BRAIN
    BRAIN --> TTS
    TTS -. fallback .-> TTS2
    TTS --> U
    TTS2 --> U
    BRAIN --> EX
    EX --> SUM
```

More detail: [`docs/architecture.md`](docs/architecture.md)

## Interview Workflow

```mermaid
flowchart TD
    A[Call starts / Arjun speaks first] --> B[Greeting + consent + language match]
    B --> C[Metadata collection]
    C --> D{Metadata complete?}
    D -- No --> C
    D -- Yes --> E[Technical interview]
    E --> F[Ask SDE question]
    F --> G[Candidate answers]
    G --> H[Follow-up / brief correction]
    H --> I{3-5 questions done<br/>or time/early exit?}
    I -- No --> F
    I -- Yes --> J[Wrap-up + next steps]
    J --> K[Post-call extraction]
```

More detail: [`docs/workflow.md`](docs/workflow.md)

## Repository Structure

```text
hireright-bilingual-ai-interviewer/
├── README.md
├── demo/
│   ├── README.txt              # recording drop location
│   ├── hindi-demo.mp4          # Hindi demo recording (original MP4)
│   └── english-demo.mp4        # English demo recording (original MP4)
├── docs/
│   ├── architecture.md
│   ├── workflow.md
│   └── technical-decisions.md
└── test-cases/
    ├── bilingual-testing.md
    └── qa-test-cases-hi-en.md
```

## Key Configuration (Verified)

| Area | Value |
|---|---|
| Agent | HireRight SDE Interviewer (`6b23c54887c02f5655d917bc`, v1 `6b23c54887c02f5655d917be`) |
| Status | In Progress (not published) |
| Primary voice | ElevenLabs Daksh (`Z55vjGJIfg7PlYv2c1k6`, multilingual, `voice_language: hi`) |
| Secondary voice | Sarvam amit (`hi-IN`, `bulbul:v3`, fallback) |
| Primary STT | Soniox (`hi`, `en`) |
| Secondary STT | Sarvam `saaras:v3` (fallback) |
| Primary LLM | CallKaro Arjuna 2.5 (temperature 3) |
| Secondary LLM | GPT-5.4 Nano |
| Post-call extraction | GPT-6 Luna primary / GPT-5.4 Nano fallback |
| Call limit | 600 seconds |
| VAD | silence 555ms, threshold 4, interrupt 0.4s/min 3 words, dynamic silence mode (2 nudges, 8s wait) |

## Test Coverage

- **Executed:** 2 manual demo runs (Hindi completed, English dropped early). See [`test-cases/bilingual-testing.md`](test-cases/bilingual-testing.md).
- **Planned QA workbook:** 16 blocks (8 scenarios × Hindi/English) in [`test-cases/qa-test-cases-hi-en.md`](test-cases/qa-test-cases-hi-en.md) (assumed scenarios; not fully executed).

## Known Limitations

- CallKaro agent schema exposes a single primary/secondary voice configuration (no per-language voice routing). The multilingual ElevenLabs primary voice was selected to support Hindi + English in one agent. See [`docs/technical-decisions.md`](docs/technical-decisions.md).
- Only two manual demo calls are claimed as executed evidence; broader QA scenarios are documented as planned coverage.
- This repo intentionally contains no secrets, tokens, phone numbers, or candidate PII.

## Screenshots to Capture (Manual)

Place screenshots in a local `docs/screenshots/` folder if you want to enrich the README before publishing:

1. CallKaro agent overview (name, status, language, voice/STT/LLM summary) — redact IDs if desired.
2. Voice configuration panel showing ElevenLabs Daksh primary + Sarvam fallback.
3. Transcriber/LLM configuration panel (primary + fallback).
4. Demo page / call start screen for the demo link.
5. Post-call extraction/result view showing structured fields (with any personal data redacted).
6. Hindi call transcript snippet (redacted) showing language match.
7. English call transcript snippet (redacted) showing language match.

## Notes

- No agent was recreated, modified, or published as part of this packaging step.
- No new test calls were made and no credits were spent.
- Do not upload this repository to GitHub without explicit approval.