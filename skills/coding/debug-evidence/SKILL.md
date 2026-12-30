---
name: debug-evidence
description: Investigate and fix a software bug, failed test, or unexpected behavior using reproducible evidence.
---

# Debug Evidence

Read the error and affected code, then establish a reproducible failing case when feasible. Check recent relevant changes and compare expected and observed behavior. If the issue crosses boundaries, trace inputs and outputs without logging secrets or personal data.

Form a specific hypothesis and test it with the least disruptive observation or experiment. Distinguish verified findings from guesses. If reproduction is unavailable, state the gap and collect the evidence needed before claiming a cause.

Add a regression test when practical, fix the confirmed cause, and rerun the reproduction and relevant tests. Report the outcome and remaining uncertainty. Do not change production state or expose sensitive logs without authorization.
