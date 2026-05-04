# Skill Quality Card for Claude Code

**Theme:** Trending Repo Modification (claude-code-plugins-plus-skills)
**One-liner:** A CLI that evaluates any Claude Code skill against your own git history, scores outputs with a judge LLM, and produces a quality card showing exactly where the skill helped or hurt.

## Problem

The claude-code-plugins-plus-skills marketplace ships 2,810 skills and 425 plugins with zero empirical quality signal. You pick a skill based on its description, add it to your Claude Code config, and hope. There is no benchmark, no baseline comparison, no way to know if a skill you installed is actually improving Claude's output on your codebase or just adding tokens and noise.

## The sketch

Given a skill file (local path or URL) and a git repo, the tool extracts real task prompts from git history — commit messages, PR titles, closed issue bodies — and uses them as eval inputs. It then calls the Claude API twice per prompt: once with the skill's system-prompt block prepended (injection mode), once without. A judge LLM scores each pair for task completion quality. Output is a quality card: pass rate delta, median latency cost in tokens, and five concrete annotated examples where the outputs diverged. A `--corpus-check` flag warns when commit messages are too terse to serve as meaningful prompts (the "fix stuff" repo problem).

Note on fidelity: skill injection is done by prepending the skill's system-prompt block to the API call, not via the Claude Code harness itself. High-signal proxy, not true execution replay.

## Why now

Claude Code skills are a new and fast-growing primitive — the marketplace went from zero to thousands of entries in months. The ecosystem needs an eval layer before it becomes a pile of unverifiable claims. Judge LLMs (Claude Sonnet) are now good enough to score open-ended task completion without ground truth labels.

## Demo surface

Terminal output showing a quality card for a well-known skill (e.g., the TypeScript refactor skill) run against a real open-source repo's git log: pass rate +12%, latency +800 tokens per call, with three "helped" examples and two "hurt" examples printed inline.

## Risks / honest take

The git-history corpus is only as good as the repo's commit hygiene — terse or noisy commit messages make the eval meaningless. The skill injection mechanism is a proxy, not true Claude Code execution, so results won't perfectly match real-world behavior. Judge LLM scoring is subjective and can be gamed by skills that produce verbose, confident-sounding output.

## Stack guess

TypeScript, `@anthropic-ai/sdk`, `simple-git`, `commander` for CLI; Claude Sonnet as judge model; optional SQLite for leaderboard persistence.

---

_Spawned from [auto-brainstorm](https://github.com/zizhao-hu/auto-brainstorm) on 2026-05-04. Theme: `trending-fix`. This repo is auto-generated — if no one stars, forks, or files an issue within 7 days, it gets garbage-collected._
