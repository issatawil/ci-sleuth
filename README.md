# CI Sleuth

**Turn a red GitHub Actions run into a cause you can prove.**

CI Sleuth is a Claude skill for investigating failing GitHub Actions workflows. It follows the failure from the run summary to the first meaningful error, compares it with the workflow and repository, and gives you a small fix with evidence. It calls out flaky tests, runner and dependency drift, permissions, secrets, billing, and upstream outages so they do not get mistaken for application bugs.

## Why this exists

Waiting for CI and maintaining pipelines are recurring sources of developer frustration. A 2025 developer survey reported that 76% of respondents were frustrated by waiting for CI pipelines and 71% by setting up, maintaining, or debugging pipelines. CI Sleuth focuses on the expensive part after a run turns red: finding the actual cause without weakening the checks that caught it.

Sources: [2025 Build Time Survey](https://www.incredibuild.com/wp-content/uploads/2025/03/2025-Build-Time-Survey-Report-.pdf) and [2025 developer frustration survey](https://www.incredibuild.com/wp-content/uploads/2025/05/WP-code-harden-not-smarter.pdf).

## What it does

- Reads the failed job and step before drawing a conclusion.
- Traces the error to the relevant workflow, source, test, dependency, or environment.
- Distinguishes deterministic failures from likely flakes and external service failures.
- Reproduces the smallest useful command locally when the environment allows it.
- Proposes a focused fix and a verification step, with evidence and uncertainty stated plainly.
- Preserves test coverage, branch protections, permissions, and secrets boundaries.

## Install

### Claude Code

Copy `skills/ci-sleuth` into your project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills
cp -R skills/ci-sleuth .claude/skills/
```

Then ask Claude Code: `Use ci-sleuth to investigate the failing Actions run <URL>.`

### Claude.ai

Download the `skills/ci-sleuth` folder and zip the `ci-sleuth` folder with `SKILL.md` at its top level, then upload it from **Settings → Capabilities → Skills**. Enable the skill and ask Claude to investigate a failing GitHub Actions run.

## Example requests

- “Why did [this Actions run](https://github.com/OWNER/REPO/actions/runs/RUN_ID) fail? Don’t change anything yet.”
- “CI passes locally but fails on Ubuntu. Find the smallest reproducible cause.”
- “Is this test flaky, or did this commit break it? Compare the recent runs and show me the evidence.”
- “Fix the first failing job without weakening the test or skipping the check.”

## How it works

The skill starts with the run summary and failed logs, then checks the exact workflow and code involved. It looks for the earliest meaningful failure rather than downstream errors, checks relevant recent runs for intermittent behavior, and reproduces a narrow command only when that is safe and useful. Its report names the failure class, evidence, confidence, smallest useful fix, and verification command.

By default, investigation is read-only. The skill does not re-run workflows, alter repository settings, expose secret values, add permissions, or weaken tests to get a green check. If you ask it to fix the issue, it makes a focused code or workflow change and verifies the result with the available local commands.

## Scope

CI Sleuth currently targets **GitHub Actions**. It can inspect local workflow files and, when `gh` is installed and authenticated, read run metadata and logs. Without GitHub access, provide the failing log or downloaded log archive. It does not require a particular language, package manager, or test framework.

## Skill file

The complete Claude skill is [`skills/ci-sleuth/SKILL.md`](skills/ci-sleuth/SKILL.md).

## Contributing

Open an issue with a sanitized failure log, the expected diagnosis, and the evidence that distinguishes it from similar causes. Remove tokens, secrets, private URLs, and customer data before sharing logs. Contributions should improve a repeatable diagnosis or correct a demonstrated failure mode.
