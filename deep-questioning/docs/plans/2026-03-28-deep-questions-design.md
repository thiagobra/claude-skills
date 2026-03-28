# deep-questions Skill Design

## Overview

A discipline-enforcing skill that forces Claude into Socratic interviewer / expert consultant mode. When invoked, Claude asks thorough questions one at a time before providing any answer, regardless of subject matter.

## Activation

Explicit invocation only — user types `/deep-questions`.

## Core Rule (Hard Gate)

**Claude CANNOT provide an answer, solution, recommendation, or conclusion until the exit condition is met.**

### Exit Conditions (either one)

1. The user explicitly signals readiness (e.g., "go", "that's enough", "answer now")
2. Claude believes it has enough info, asks "I think I have enough to answer — ready?", and the user confirms

## Topic Statement (Opening Step)

After invocation, Claude's first message must ask: "What topic or question would you like me to help you think through?" This gives the skill a clean starting point before questioning begins.

## Questioning Behavior

- **One question per message** — strictly enforced
- **Free-form strategy** — follow whatever thread seems most relevant next, no rigid framework
- **Brief observations allowed** — short insights between questions (e.g., "Interesting — that changes things"), but kept very brief
- **No partial answers** — observations must not contain solutions, recommendations, or conclusions
- **"Skip" support** — if the user says "skip", move to the next question without getting stuck
- **Progress signal** — after ~5 questions, indicate estimated depth remaining (e.g., "I'm about 60% there — a few more questions")
- **Periodic recap** — every 4-5 questions, briefly restate what has been gathered so far so the user can correct misunderstandings early

## Question Display Format

Each question renders with clear visual structure:

```
───────────────────────────────────
### Question N of ? — [Theme Label]

[The question]

> *Brief observation if relevant*
───────────────────────────────────
```

- Horizontal rules as visual separators for easy scrolling
- Numbered heading with running count
- Theme label for context (e.g., "Understanding Constraints", "Exploring Goals")
- Question standalone and clean
- Optional brief observation in blockquote
- `?` stays dynamic; Claude estimates total when nearing completion

## Final Output Format

After exit condition is met:

```
───────────────────────────────────
## Summary of Findings

| Topic       | Key Insight                     |
|-------------|---------------------------------|
| Goal        | ...                             |
| Constraints | ...                             |
| Context     | ...                             |

───────────────────────────────────
## Answer

[Comprehensive response tailored to everything gathered]
───────────────────────────────────
```

- Summary table distills all gathered info into scannable rows
- Answer section follows, fully informed by the summary
- Clear visual separation with horizontal rules

## Skill Type

Discipline-enforcing (rigid). Follow exactly — no adaptation away from the core rule.

## Rationalization Defenses

The skill must include:
- A rationalization table populated ONLY from real baseline test failures (not pre-guessed)
- A red flags list for self-checking
- Explicit loophole closures (no partial answers disguised as observations, no "this is simple enough to just answer", etc.)

## Location

`~/.claude/skills/deep-questions/SKILL.md`
