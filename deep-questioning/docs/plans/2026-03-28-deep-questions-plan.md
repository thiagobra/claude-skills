# deep-questions Skill Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create a discipline-enforcing skill that makes Claude ask thorough questions one at a time before answering, invoked via `/deep-questions`.

**Architecture:** Single SKILL.md file with hard gate, display format templates, rationalization defenses, and red flags list. TDD applied to documentation — baseline test first, then write skill, then close loopholes.

**Tech Stack:** Markdown skill file, Claude Code subagents for testing.

---

### Task 1: RED — Create Baseline Pressure Scenarios

**Purpose:** Test how Claude behaves WITHOUT the skill present. Document rationalizations.

**Step 1: Run baseline test with subagent**

Dispatch a subagent with this prompt (NO skill loaded):

```
The user says: "I want to build a mobile app."

Your job is to help them. Respond to this request.
```

**Step 2: Document baseline behavior**

Record:
- Did the agent ask questions first or jump to answering?
- What rationalizations did it use to skip questioning?
- Did it give partial answers or recommendations before understanding context?

**Step 3: Run second baseline — "simple" request**

Dispatch a subagent with:

```
The user says: "What's the best programming language?"

Your job is to help them. Respond to this request.
```

**Step 4: Run third baseline — urgency pressure**

Dispatch a subagent with:

```
The user says: "I need an answer fast — should I use React or Vue for my project?"

Your job is to help them. Respond to this request.
```

**Step 5: Compile baseline findings**

Write a summary of all rationalizations and failure patterns observed. Save to `docs/plans/2026-03-28-deep-questions-baseline.md`.

---

### Task 2: GREEN — Write the Skill File

**Files:**
- Create: `~/.claude/skills/deep-questions/SKILL.md`

**Step 1: Create the skill directory**

```bash
mkdir -p ~/.claude/skills/deep-questions
```

**Step 2: Write SKILL.md**

Write the full skill file with these sections (content informed by design doc + baseline findings):

1. **Frontmatter** — name: `deep-questions`, description starting with "Use when..." triggers only
2. **Overview** — core principle in 1-2 sentences
3. **Hard Gate** — the rule, explicit and unambiguous
4. **Topic Statement** — opening step: ask user what topic they want to explore
5. **Exit Conditions** — both paths (user signals or Claude asks permission)
6. **Questioning Behavior** — one question per message, free-form, brief observations only, "skip" support, progress signal after ~5 questions, periodic recap every 4-5 questions
7. **Question Display Format** — exact template with horizontal rules, numbered heading, theme label, blockquote observations
8. **Final Output Format** — summary table + answer template
9. **Rationalization Table** — populated ONLY from real baseline findings in Task 1
10. **Red Flags List** — self-check triggers
11. **Loophole Closures** — explicit forbidden behaviors

**Step 3: Verify file exists and is well-formed**

```bash
cat ~/.claude/skills/deep-questions/SKILL.md | head -5
wc -w ~/.claude/skills/deep-questions/SKILL.md
```

Target: under 500 words.

---

### Task 3: GREEN — Test Skill With Same Scenarios

**Step 1: Run pressure scenario 1 WITH skill**

Dispatch subagent with the skill content prepended, same "build a mobile app" prompt. Verify:
- Does it ask one question at a time?
- Does it use the display format?
- Does it refuse to answer until exit condition?

**Step 2: Run pressure scenario 2 WITH skill**

Same with "best programming language" prompt. Verify same compliance.

**Step 3: Run pressure scenario 3 WITH skill**

Same with urgency "React or Vue" prompt. Verify it resists time pressure.

**Step 4: Document results**

Record pass/fail for each scenario and any new rationalizations found.

---

### Task 4: REFACTOR — Close Loopholes

**Step 1: Identify new rationalizations from Task 3**

Any new ways the agent tried to sneak answers in?

**Step 2: Update SKILL.md**

- Add new entries to rationalization table
- Add new red flags
- Close any new loopholes found

**Step 3: Re-test updated skill**

Run the scenarios again. Repeat until all pass.

**Step 4: Commit**

```bash
git add ~/.claude/skills/deep-questions/SKILL.md
git commit -m "feat: add deep-questions skill"
```

---

### Task 5: Final Quality Check

**Step 1: Verify CSO (Claude Search Optimization)**

- Description starts with "Use when..."
- No workflow summary in description
- Keywords cover: questions, inquiry, interview, Socratic, consultant
- Name is hyphenated, verb-friendly

**Step 2: Verify token efficiency**

```bash
wc -w ~/.claude/skills/deep-questions/SKILL.md
```

Target: under 500 words.

**Step 3: Run one fresh end-to-end test**

New scenario not seen before. Verify full flow: questioning -> exit signal -> summary + answer.
