# Model choices

**Date:** 29 December 2026

## What my app shows today

- **Opus:** 5.6, 5.5, 5, 4.8, 4.7, 4.6, 3
- **Sonnet:** 5.6, 5.5, 5
- **Haiku:** 5.5
- **Fable:** 5, 5.1, 5.2 (credit purchase only)
- **Effort:** Low, Medium, High (levels change with the model)

## My choices

| Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Opus 5.6 | Medium | there is decision involves about holding a customer and have impact on the business |
| Month-end report | Opus 5.6 | Medium | Claude running code should be used for adding up and for explaining reference to be given to respective attached document of policy. I chose Opus 5.6 at Medium effort considering the sensitivity of decision making |
| Drafting a reminder | Haiku 5.5 | Medium | Both AI model and I can catch the mistake based on context and crosschecking. |
| Summarising a customer email | Opus 5.6 | Medium | I can use higher model to cross check summaries so that nothing important is missed out. I perfer Opus 5.6 with medium efforts to make summaries for decision makers. |
| Decision note for Amira | Opus 5.6 | Medium | I chose Opus 5.6 medium for this as it is strategic document. |

## Tested

My Harbourline runs, from `field-notes.md` rows 7a and 7b:

| Run | Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|---|
| 7a | Opus 5.6, Low | 3 seconds | Answer is right | Yes, right policy sections, quoted exactly, whole line | opus mentions names of Credit Controller and Finance Manager and it also refer to file customers.csv to check limit of customers |
| 7b | Haiku 5.5, Low | 2 seconds | Yes answer is right | Yes, right policy sections, quoted exactly, whole line | Does not mention names or customers.csv |

*Claude's note: checked against the policy, 7b quotes parts of lines, not whole lines. Its quote from 4.4 leaves out the written payment plan condition.*

**The cheaper setting is good enough for:** drafting a reminder. Both AI model and I can catch the mistake based on context and crosschecking.

**What always picking the strongest would cost Copperleaf:** a stronger setting take longer. if people trust the strongest model every time they are wasting time as well as money
