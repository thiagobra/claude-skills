# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

A Claude Code skill repository containing `deep-questions` — a discipline-enforcing Socratic inquiry skill invoked via `/deep-questions`. The skill forces Claude to ask one question at a time before providing any answer, using a hard gate pattern.

## Repository Structure

- `SKILL.md` — The production skill file (the only deliverable)
- `docs/plans/` — Design spec, implementation plan, and baseline test findings

## Development Methodology

Skills in this repo follow **behavioral TDD**:

1. **RED** — Run pressure scenarios without the skill, document rationalizations and failure patterns
2. **GREEN** — Write the skill to handle baseline scenarios
3. **REFACTOR** — Test with skill loaded, identify new loopholes, update defenses, re-test

Testing is done by dispatching Claude Code subagents with/without the skill prepended, using realistic user prompts that pressure the agent to skip the intended behavior.

## Skill Architecture Pattern

Discipline-enforcing skills use a multi-layer defense structure:

1. **Hard gate** — Non-negotiable core rule (e.g., cannot answer until exit condition)
2. **Rationalization table** — Maps real failure modes found during testing to closures
3. **Red flags list** — Self-check triggers so the agent detects its own bad behavior
4. **Forbidden behaviors** — Explicit loophole closures

The rationalization table must only contain entries derived from actual test observations, not hypothetical ones.

## Key Conventions

- Skill frontmatter `description` must start with "Use when..." for Claude search optimization
- Skill names use kebab-case
- Plan/doc filenames include date prefix: `YYYY-MM-DD-<purpose>.md`
- Commits are co-authored with Claude
