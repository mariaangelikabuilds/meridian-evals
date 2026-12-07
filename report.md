# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.039 | 2.32s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.79s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.32s | $0.003303 |
| real-donor-export | yes | P2 | software | 0.65 | 2.32s | $0.00297 |
| real-partner-mailbox | known gap | P2 | software | 0.72 | 2.62s | $0.003516 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 3.28s | $0.004179 |
| calm-phish-click | yes | P2 | security | 0.75 | 3.18s | $0.003585 |
| quiet-security-tell | yes | P2 | security | 0.55 | 3.29s | $0.003792 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.1s | $0.00291 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.79s | $0.002445 |
| everything-down | yes | P1 | network | 0.9 | 1.96s | $0.002493 |
| vague-slowness | yes | P4 | software | 0.6 | 2.28s | $0.002853 |
| ransom-note | yes | P1 | security | 0.98 | 2.18s | $0.002937 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.32s | $0.004053 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 4.77s | $0.00022 |
| real-donor-export | yes | P2 | software | 0.9 | 1.39s | $0.000178 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 2.23s | $0.000178 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 2.92s | $0.000192 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.51s | $0.00018 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.55s | $0.000194 |
| vip-lockout | yes | P2 | access | 0.9 | 1.79s | $0.000182 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.76s | $0.000134 |
| everything-down | yes | P1 | outage | 0.9 | 1.4s | $0.00018 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.92s | $0.000185 |
| ransom-note | yes | P1 | security | 0.9 | 1.6s | $0.000179 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.82s | $0.000182 |
