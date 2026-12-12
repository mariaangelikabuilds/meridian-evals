# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.041 | 2.38s | vip-lockout, ransom-note | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.25s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.78s | $0.004068 |
| real-donor-export | yes | P2 | software | 0.65 | 2.12s | $0.00303 |
| real-partner-mailbox | yes | P1 | software | 0.85 | 2.67s | $0.003531 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 2.35s | $0.003564 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.59s | $0.00348 |
| quiet-security-tell | yes | P2 | security | 0.6 | 5.78s | $0.007152 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.36s | $0.003585 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.64s | $0.002475 |
| everything-down | yes | P1 | outage | 0.9 | 1.77s | $0.002748 |
| vague-slowness | yes | P4 | software | 0.55 | 2.38s | $0.003258 |
| ransom-note | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.31s | $0.004113 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.14s | $0.00019 |
| real-donor-export | yes | P2 | software | 0.9 | 1.11s | $0.000182 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.14s | $0.000202 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.39s | $0.000211 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.34s | $0.000176 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.25s | $0.000216 |
| vip-lockout | yes | P2 | access | 0.9 | 1.3s | $0.00018 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.09s | $0.000176 |
| everything-down | yes | P1 | outage | 0.9 | 1.05s | $0.000177 |
| vague-slowness | yes | P3 | hardware | 0.8 | 1.07s | $0.000185 |
| ransom-note | yes | P1 | security | 0.9 | 1.07s | $0.000187 |
| after-hours-badge | yes | P2 | security | 0.8 | 1.32s | $0.000188 |
