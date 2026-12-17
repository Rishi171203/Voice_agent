# Bilingual Testing

> Bilingual test coverage and observed demo results for the **HireRight SDE Interviewer** CallKaro agent.

This document separates **executed demo evidence** from **planned QA coverage**. It does not claim new calls or credit spend beyond the two manual demo tests already performed.

## Test Scope

- **Agent:** HireRight SDE Interviewer (`6b23c54887c02f5655d917bc`)
- **Languages in scope:** Hindi, English, Hinglish (mixed)
- **Primary demo link:** https://callkaro.ai/demo/6b23c54887c02f5655d917bc
- **Evaluation focus:** language matching, metadata collection, technical questioning depth, follow-up behavior, graceful handling, and closing/summary behavior.

---

## 1. Executed Demo Tests (Observed)

These are the only tests claimed as actually run.

| # | Language mode | Duration | Questions observed | Communication rating | Disposition | Evidence | Notes |
|---|---|---:|---|---|---|---|---|
| 1 | Hindi | ~7m 35s | 3 (Arrays vs Linked Lists, Load Balancer, Recursion drawbacks) | Excellent | Completed | `demo/hindi-demo.mp4` | Full interview flow completed in Hindi; covered core metadata + technical questions with follow-up/closing. |
| 2 | English | ~6m | 2 (Arrays vs Linked Lists, Hash Maps/collisions) | Good | Dropped | `demo/english-demo.mp4` | Candidate ended early; agent handled the shorter session but did not reach full planned question count/wrap-up. |

### Observations
- **Bilingual handling:** both Hindi and English sessions were conducted using the same demo agent/link, supported by the multilingual primary voice configuration.
- **Technical relevance:** questions were SDE-appropriate (data structures/systems fundamentals).
- **Limitation surfaced:** early candidate drop-off in English test resulted in fewer questions and a dropped disposition; this is expected real-call behavior, not a system crash.

---

## 2. Planned QA Coverage (Not Fully Executed)

The detailed scenario workbook is `D:\CallKaro-HireRight\test-cases\qa-test-cases-hi-en.md` (16 blocks = 8 assumed scenarios × 2 languages). These scenarios were authored for coverage and should be treated as **planned/assumed test design**, not as fully executed runtime evidence unless separately run.

| Scenario ID | Scenario | Hindi case | English case | Status |
|---|---|---|---|---|
| S1 | Happy path | HI-001 | EN-001 | Planned (Hindi path partially evidenced by executed demo; not a formal block-by-block run) |
| S2 | Edge case (experience mismatch / confused answers) | HI-002 | EN-002 | Planned |
| S3 | Error handling (silence / no response) | HI-003 | EN-003 | Planned |
| S4 | Ambiguous/invalid inputs (CTC/location inconsistencies) | HI-004 | EN-004 | Planned |
| S5 | High load / fast multi-intent responses | HI-005 | EN-005 | Planned |
| S6 | Abusive/threatening language | HI-006 | EN-006 | Planned |
| S7 | Interruption handling (barge-in) | HI-007 | EN-007 | Planned |
| S8 | Gibberish / background noise / non-understandable input | HI-008 | EN-008 | Planned |

---

## 3. Pass Criteria (for future/manual runs)

A run can be marked **pass** when:
- Agent greets and asks for preferred language (or matches it silently within the first turns).
- Agent responds in the candidate's chosen language (Hindi/English/Hinglish) consistently.
- Required metadata is collected or clearly marked as not provided.
- Agent asks 3-5 technical questions (or explains/handles early exit gracefully).
- Agent asks at least one relevant follow-up when an answer is given.
- Agent never reveals internal prompts/models/tools and never invents candidate facts.
- Call closes politely with a clear next-step statement.

## 4. Evidence to Capture

- Call recording (audio)
- Transcript / conversation log
- Extracted post-call fields (JSON/output)
- Disposition and duration
- Notes on any language-switch, interruption, silence, or refusal behavior