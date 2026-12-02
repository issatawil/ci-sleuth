---
name: ci-sleuth
description: Investigate failing GitHub Actions runs, red checks, CI-only failures, flaky tests, and build or deploy pipeline errors. Use when asked why an Actions run failed, to compare failed runs, reproduce a CI failure, or make a focused fix to a failing workflow. Does not apply to designing a new CI system or auditing workflow security generally.
---

# CI Sleuth

Find the earliest meaningful failure, establish its cause from evidence, and recommend the smallest safe correction. Do not optimize for a green check at the expense of correctness.

## Operating rules

- Start read-only. Do not rerun, cancel, or dispatch workflows; change repository settings; create or edit secrets; or push commits unless the user explicitly asks for that action.
- Never print, copy into a report, or ask the user to reveal secret values. Report only whether a required secret appears to be missing or unavailable.
- Do not skip, delete, quarantine, weaken, or broaden a test or check just to make CI pass. If a test is flaky, diagnose and fix the source of nondeterminism; propose temporary quarantine only when the user asks or the team’s policy supports it.
- Do not assume the first red line is the root cause. Find the earliest causal error and distinguish it from later cascading failures.
- Separate observed facts from hypotheses. Give a confidence level and say what evidence would resolve remaining uncertainty.
- Preserve the repository’s existing toolchain and conventions. Avoid dependency upgrades or workflow rewrites when a narrower change explains the failure.
- If a proposed fix changes permissions, secret handling, branch protections, release behavior, or deployment policy, explain the impact and wait for the user's explicit approval before applying it.

## Investigation

### 1. Establish the run and failure boundary

Use the run URL or ID the user supplied. If there is no run URL, ask for one or for the failed job log; do not guess which run to inspect. When `gh` is available and authenticated, use read-only commands such as:

```bash
gh run view RUN_ID
gh run view RUN_ID --log-failed
```

Identify the event, commit SHA, branch, runner image, matrix leg, failed job and step, and whether jobs were failed, skipped, or cancelled. Do not dump all workflow logs if the failed job log is available.

If GitHub access is unavailable, work from the supplied log or log archive. State which evidence is missing instead of implying that remote history was checked.

### 2. Find the first causal error

Read from the start of the failing step far enough to distinguish setup errors from the final nonzero exit. Record the exact command and concise error excerpt. Treat later failures as consequences until shown otherwise.

Inspect only the related files: the failing workflow under `.github/workflows/`, referenced scripts, dependency manifests and lockfiles, test or build configuration, and code named by the error. Check the commit diff when accessible. Follow reusable workflows and composite actions only as far as needed to explain the failure.

### 3. Classify before proposing a fix

Choose the best-supported class; more than one can contribute:

| Class | Evidence to look for |
|---|---|
| Application or test regression | Assertion, compile, lint, or runtime failure tied to changed code; reproduces on the same revision. |
| Workflow/configuration defect | Wrong path, condition, working directory, matrix value, output, shell, or step ordering; compare intended inputs with evaluated values. |
| Runner/environment drift | Missing system package, OS or architecture difference, changed hosted image, locale/timezone assumption, or tool version mismatch. |
| Dependency resolution | Lockfile mismatch, unavailable package, incompatible version, registry authentication, or resolution that differs from the committed lockfile. |
| Flaky test or race | Same commit and setup produce different outcomes; timing, order, shared state, retries, or resource contention correlate with the failure. One rerun is a clue, not proof. |
| Permissions or secret availability | API reports forbidden/unauthorized or a required secret is unavailable in this event context. Never infer or expose the secret's value. |
| Runner, service, or quota issue | Queue/provisioning failures, service errors, rate limits, billing/storage limits, or failures across unrelated jobs/repos at the same time. |

Check earlier and later runs for the same workflow/job and commit when available. For intermittent failures, compare the run attempts and the surrounding conditions. A successful rerun alone does not establish a flaky test; a repeated error alone does not establish an application bug.

### 4. Reproduce narrowly

First inspect the project's documented commands and CI setup. If the relevant command is safe and dependencies are already present, run the smallest reproduction that matches CI inputs. Do not install packages, run migrations against shared systems, access production, or execute untrusted workflow scripts without checking their effects first.

Compare local and CI facts that matter to the observed error: OS, architecture, runtime/tool version, command, environment variables by presence only, working directory, locale/timezone, and dependency lock state. If local reproduction is not equivalent or is unavailable, say so and rely on the CI evidence.

### 5. Make a focused correction when asked

Explain the diagnosis and proposed change before applying it if the cause is uncertain or the change has policy/security impact. Otherwise, make the narrowest change that addresses the evidenced cause. Keep checks enabled and preserve pinned versions, permissions, and release behavior unless changing them is the diagnosed fix and the user has approved the impact.

Run the targeted local verification supported by the repository. Report exactly what ran and its result. Do not claim the hosted workflow is green unless a new hosted run has actually completed; do not start one without authorization.

## Response format

Keep the response concise and evidence based:

1. **Finding:** failure class and confidence (high / medium / low).
2. **Evidence:** failed job/step, exact causal error, and the relevant workflow/code or run comparison.
3. **Cause:** why this produced the observed result; distinguish proven facts from inference.
4. **Fix:** the smallest change, or the next diagnostic needed if unresolved.
5. **Verification:** command and result, or clearly state that hosted verification remains pending.

If several independent issues failed, rank them by the earliest causal blocker and handle one root cause at a time.
