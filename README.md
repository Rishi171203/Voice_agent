# HireRight — Bilingual AI SDE Interviewer 🎙️

**An AI-powered voice interviewer for first-round Software Development Engineer (SDE) screening in English, Hindi, and Hinglish.**

HireRight simulates an initial technical interview over a voice call. It asks programming and computer science questions, listens to candidate responses, handles conversational follow-ups, and generates structured post-interview insights for recruiters.

Built and configured using the **CallKaro AI voice agent platform**.

---

## 🎯 The Problem

Recruiters often spend significant time conducting repetitive first-round technical screening calls.

This creates challenges:
- Repeatedly asking candidates similar technical questions.
- Scheduling and conducting initial screening calls at scale.
- Communicating with candidates who prefer different languages.
- Converting unstructured conversations into useful hiring insights.

## 💡 The Solution

HireRight provides a conversational AI interviewer that:

- Conducts voice-based technical screening.
- Supports English, Hindi, and Hinglish conversations.
- Asks questions on programming fundamentals and computer science.
- Evaluates responses conversationally and asks relevant follow-up questions.
- Extracts structured candidate information after the call.
- Generates a summary to support recruiter review.

## 🎧 Live Demo Recordings

Explore actual test calls conducted with the configured agent.

| Language | Recording |
|---|---|

[▶ Listen to English Demo](CallKaro-HireRight/demo/english-demo.mp4)
[▶ Listen to Hindi Demo](CallKaro-HireRight/demo/hindi-demo.mp4)

These are real test-call recordings, not scripted sample conversations.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Candidate] --> B[Voice Call]
    B --> C[Speech-to-Text]
    C --> D[CallKaro AI Agent]
    D --> E[LLM Processing]
    E --> F[Interview Questions]
    F --> G[Text-to-Speech]
    G --> B
    B --> H[Conversation Transcript]
    H --> I[Post-Call Extraction]
    I --> J[Structured Candidate Insights]
    J --> K[Recruiter Review]
```

## ⚙️ Technology Stack

| Component | Technology |
|---|---|
| Voice Agent Platform | CallKaro AI |
| Primary Speech-to-Text | Soniox |
| Secondary Speech-to-Text | Sarvam Saaras v3 |
| Primary Text-to-Speech | ElevenLabs |
| Secondary Text-to-Speech | Sarvam |
| Primary LLM | Arjuna 2.5 (CallKaro) |
| Secondary LLM | GPT-5.4 Nano |
| Post-call Processing | GPT-6 Luna |
| Conversation Languages | English, Hindi, Hinglish |

## 🧠 Key Engineering Decisions

### 1. Bilingual Conversation Support

The agent is configured to handle English and Hindi conversations, including Hinglish responses.

A multilingual primary voice is used to support language flexibility within the same agent version.

### 2. Speech Recognition Fallback

Soniox is configured as the primary transcription provider, with Sarvam Saaras v3 as a secondary fallback.

The fallback configuration is designed to provide an alternative transcription path when the primary provider fails.

### 3. Voice Generation Fallback

ElevenLabs is configured as the primary voice provider, with Sarvam as the secondary provider.

### 4. Structured Post-Call Extraction

Instead of relying only on a raw transcript, the agent extracts useful candidate information:

- Candidate name
- College and graduation year
- Technical skills
- Experience
- Interview responses
- Communication assessment
- Candidate interest
- Interview disposition
- HR summary

### 5. Interview Flow

The agent follows a structured first-round screening flow:

1. Greet the candidate.
2. Introduce the interview process.
3. Ask technical questions.
4. Listen to and assess responses.
5. Ask follow-up questions where appropriate.
6. Close the interview.
7. Generate structured post-call information.

## 🧪 Testing & Validation

Two demonstration calls were conducted.

| Test | Language | Result |
|---|---|---|
| Test Call 1 | English | Completed partially; candidate ended the call during the interview |
| Test Call 2 | Hindi | Completed three technical questions |

Topics covered during the test calls included:

- Arrays vs Linked Lists
- Hash Maps and collisions
- Load Balancers
- Recursion and its disadvantages

The recordings are included in the `demo/` directory.

**Note:** These are functional demonstration calls, not a statistically validated evaluation of production performance.

## ⚠️ Known Limitations

- The agent depends on the capabilities and availability of the CallKaro platform and configured providers.
- The current voice configuration supports one primary voice and one secondary fallback voice, rather than separate voices mapped to each language.
- Speech recognition and voice quality can vary depending on accents, background noise, and network conditions.
- AI-generated assessments should support recruiter decisions, not replace human hiring judgment.
- The project has been tested through demonstration calls; large-scale production reliability and performance have not been established.

## 📁 Repository Structure

```text
hireright-bilingual-ai-interviewer/
│
├── demo/
│   ├── english-demo.mp4
│   └── hindi-demo.mp4
│
├── docs/
│   ├── architecture.md
│   ├── technical-decisions.md
│   └── workflow.md
│
├── test-cases/
│   ├── bilingual-testing.md
│   └── qa-test-cases-hi-en.md
│
├── .gitignore
└── README.md
```

## 🚀 What I Learned

Working on this project involved practical experience with:

- Designing conversational AI workflows.
- Configuring multilingual voice agents.
- Understanding speech-to-text and text-to-speech pipelines.
- Working with multiple LLM and voice providers.
- Designing fallback strategies.
- Structuring post-call data extraction.
- Testing conversational flows using real voice calls.
- Identifying platform-level limitations and making engineering trade-offs.

## 👨‍💻 Author

**Rishi Singh**

AI & Backend Developer | Generative AI | Voice AI | Full Stack Development

- GitHub: [Rishi171203](https://github.com/Rishi171203)
- LinkedIn: [Connect with me](https://www.linkedin.com/)

---

*Built as a practical Voice AI project demonstrating bilingual conversational interviewing and structured candidate screening.*
