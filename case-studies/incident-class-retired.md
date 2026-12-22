# Case study: an incident class retired

Pawan Yadav · Independent Contractor, 10+ years · Client engagement under NDA

**The problem.** One slow dependency could take the rest of the platform down. Retries piled onto struggling services, Sev1 and Sev2 incidents ran at 6 a week, and an incident took 38 minutes to detect and 92 minutes to resolve.

**The call.** Fix the class, not the incident. An incident closes with the code that prevents its whole class, not a longer runbook.

**What changed**

- Measured first: OpenTelemetry tracing, Datadog and SLOs, so each decision had a number behind it.
- Timeouts, jittered retry budgets, circuit breakers, bulkheads and load shedding became the default for every service, not a per-team choice.
- Failure handled at the edge, so one slow dependency could no longer take the rest down.
- SLO burn-rate alerts replaced noisy thresholds, so the right person was paged for the right reason.

**Result**

| Measure | Before | After |
| --- | --- | --- |
| Retry storms | 9 | 0 |
| Sev1/2 incidents a week | 6 | 1 |
| Time to detect | 38 min | 7 min |
| Time to resolve | 92 min | 19 min |
| Night pages | 5.2 | 0.6 |

**Where this fits.** Principal or staff platform work, site reliability and observability leadership, and fractional CTO engagements where incidents are slowing the roadmap.

[Book 30 minutes](https://calendar.app.google/V6ydBoBRnKri65m29) · [All case studies](../README.md#case-studies)
