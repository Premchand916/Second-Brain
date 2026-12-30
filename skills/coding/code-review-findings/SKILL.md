---
name: code-review-findings
description: Review code changes for bugs, regressions, security issues, and missing tests without modifying files unless asked.
---

# Code Review Findings

Inspect the requested diff and enough surrounding code and tests to understand the changed behavior. Prioritize concrete defects introduced by the change, including incorrect results, broken contracts, data loss, authorization errors, and missing regression coverage.

For each finding, identify the triggering conditions, the consequence, and the precise file and line. Order findings by severity. Check whether a suspected issue is actually reachable and supported by the code; label uncertainty instead of inventing behavior. Avoid style-only findings unless they create a concrete problem.

Lead with actionable findings, then summarize assumptions and test gaps. If no actionable defects are found, say so and identify any meaningful residual risk. Do not edit files during a review-only request.
