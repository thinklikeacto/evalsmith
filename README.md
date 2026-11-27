# evalsmith

Testing for AI apps: traces, datasets, scorers, and a CI gate that blocks a PR when quality drops.

**Status:** v0, design stage. Nothing to install yet. Target: v0.1 on PyPI, Feb 2027.

## Problem

Most teams test LLM features the way code was tested before unit tests: change a prompt, try five inputs by hand, merge. Three things go wrong.

- **Regressions are invisible.** A prompt change that fixes one case quietly breaks others. Users find out first.
- **LLM-as-judge scores are trusted without being checked.** If the judge disagrees with humans a third of the time, its score is noise. Few teams measure this.
- **Agents are graded only on the final answer.** An agent that gets the right answer after calling the wrong tool three times, or after sending data it shouldn't to a tool, still passes.

Tools exist for the pieces: tracing platforms, eval libraries, hosted dashboards. Turning them into "this PR made the app worse, block it" is still custom glue code in every team.

## Goals (v0.1)

1. **Tracing adapter**: OpenTelemetry spans from your app into Langfuse, so every eval result links to its full trace.
2. **Datasets**: versioned test cases (input, reference answer or expected behaviour, tags), written by hand or pulled from production traces.
3. **Pluggable scorers**: rule-based (exact match, regex, JSON schema), reference-based (comparison to a gold answer), and LLM-as-judge.
4. **Judge calibration**: measure judge agreement with human labels before relying on its scores.
5. **Agent trajectory evals**: check the path (which tools were called, in what order, with what arguments), not just the final output.
6. **CLI runner**: `evalsmith run` locally, producing a JSON + markdown report.
7. **CI gate**: a reusable GitHub Action that compares a PR's results against the main-branch baseline and fails on regression past a threshold.
8. **Red-team packs and model comparison**: starter suites for prompt injection and data leakage, and the same suite run across prompts or models side by side.

Two example apps in `examples/` show the framework isn't tied to one use case:

- `pr-review-agent`: GitHub App, RAG over code, MCP tools, LangGraph, human approval step
- `rag-qa`: a plain retrieval Q&A app

## Non-goals

- **Not a hosted platform.** No SaaS, no accounts. Reports are files; Langfuse (or any OTel backend) is the UI.
- **Not an observability backend.** evalsmith emits and reads traces but doesn't store them.
- **Not a model benchmark.** It tests *your app on your data*, not models on public leaderboards.
- **Not training or fine-tuning.**
- **Not a safety guarantee.** Red-team packs are a starting point, not a security audit.
- **Not every stack on day one.** v0.1 targets Python apps, with LangGraph first.
