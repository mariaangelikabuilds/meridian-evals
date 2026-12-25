# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0436 | 2.67s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 0.86s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.67s | $0.003813 |
| real-donor-export | yes | P2 | software | 0.65 | 1.92s | $0.00276 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.3s | $0.003516 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.73s | $0.004179 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.64s | $0.00345 |
| quiet-security-tell | yes | P2 | security | 0.62 | 4.6s | $0.006807 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.83s | $0.003495 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.57s | $0.00246 |
| everything-down | yes | P1 | network | 0.9 | 1.95s | $0.002808 |
| vague-slowness | yes | P4 | software | 0.55 | 1.93s | $0.002898 |
| ransom-note | yes | P1 | security | 0.98 | 2.88s | $0.002847 |
| after-hours-badge | yes | P2 | security | 0.72 | 3.93s | $0.004608 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.52s | $0.000186 |
| real-donor-export | yes | P1 | software | 0.95 | 0.86s | $0.000179 |
| real-partner-mailbox | yes | P1 | software | 0.9 | 1.01s | $0.000218 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 0.88s | $0.000214 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.82s | $0.000176 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.89s | $0.000204 |
| vip-lockout | yes | P2 | access | 0.9 | 0.9s | $0.000201 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.74s | $0.000155 |
| everything-down | yes | P1 | outage | 1 | 0.83s | $0.000195 |
| vague-slowness | yes | P3 | software | 0.7 | 0.84s | $0.000153 |
| ransom-note | yes | P1 | security | 0.9 | 0.72s | $0.000158 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.71s | $0.00017 |
