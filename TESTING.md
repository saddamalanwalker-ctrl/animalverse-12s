# Testing Policy

This document defines when and how to run checks for AnimalVerse Studio. The goal is to catch regressions without repeatedly running the same unchanged test.

## 1. When to run tests

- Run the relevant targeted check after a small, isolated change whenever a targeted check exists.
- Run the full Smoke Test after changes that affect application startup, shared JavaScript, navigation, core workflows, prompt generation, validation, or other cross-mode behavior.
- Run the full Smoke Test before treating a substantial change as release-ready.
- Documentation-only changes do not require a Smoke Test unless the documentation change also modifies executable workflow or application files.

## 2. Do not repeat unchanged tests

- Do not repeatedly run the same Smoke Test against the same code when no relevant code has changed.
- If a run is still queued or in progress, wait for that run instead of starting another identical run.
- If a test fails, inspect the complete relevant job log and collect all failures before editing code.
- Fix related failures together where practical, then run the smallest relevant verification once.
- If the same failure remains after a fix, investigate the root cause and test assumptions; do not keep rerunning without a meaningful code or test change.

## 3. After a fix

1. Identify the failing assertion and the code or behavior it checks.
2. Check whether other failures in the same run share the same cause.
3. Make the fix while preserving unrelated functionality.
4. Run a targeted check if it adequately covers the change; otherwise run the full Smoke Test.
5. Review the complete result, including every job and step that matters.
6. If the verification passes and no relevant code changes follow, do not rerun it unnecessarily.

## 4. Smoke Test result reporting

- Report **PASS** only when the relevant Smoke Test run has completed successfully.
- Report **FAIL** when the run concludes with a failure; include the failing check and a concise explanation.
- Report **QUEUED** or **IN PROGRESS** when the run has not completed. Never describe an unfinished run as passed.
- Distinguish Smoke Test status from GitHub Pages deployment status. One does not prove the other.

## 5. GitHub Pages deployment

- A successful commit does not by itself prove that the live site has been updated.
- Say that a change is deployed/live only after the corresponding GitHub Pages deployment workflow has completed successfully.
- If deployment is queued or running, report that it is still pending.
- If deployment fails, inspect its logs and resolve the deployment issue before claiming the live site contains the change.

## 6. Scope and regression safety

- Episode Mode and Viral Short Mode must remain isolated where their specifications require separate behavior.
- After changing shared code, verify both modes when the change could affect both.
- Do not weaken or remove an existing test merely to make a run pass. Update a test only when its expectation is demonstrably incorrect, and preserve the intended product requirement.
- Keep test output and failure reports specific: workflow/run, failing job or assertion, and the relevant log evidence.

## 7. Quick decision guide

| Change or situation | Recommended verification |
| --- | --- |
| Documentation-only change | No Smoke Test normally |
| Small isolated UI/text change | Targeted check, if available |
| Prompt builder or validator change | Relevant targeted check; full Smoke Test if shared or cross-mode |
| Shared JavaScript, startup, navigation, or core workflow change | Full Smoke Test |
| Before a substantial release | Full Smoke Test and successful Pages deployment |
| Same code, same test, no new evidence | Do not rerun |

**Core rule:** Test after meaningful changes, diagnose failures from complete logs, fix related issues together, and never claim a test or deployment passed until its workflow has actually completed successfully.
