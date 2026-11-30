# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0405 | 2.36s | vip-lockout, ransom-note | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.46s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.32s | $0.003633 |
| real-donor-export | yes | P2 | software | 0.7 | 1.95s | $0.002835 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.01s | $0.003321 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.37s | $0.003234 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.67s | $0.003585 |
| quiet-security-tell | yes | P2 | security | 0.55 | 7.37s | $0.008547 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.59s | $0.003195 |
| routine-onboarding | yes | P4 | access | 0.9 | 2.07s | $0.002415 |
| everything-down | yes | P1 | outage | 0.9 | 1.79s | $0.002643 |
| vague-slowness | yes | P4 | software | 0.55 | 2.36s | $0.003063 |
| ransom-note | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.79s | $0.004053 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.41s | $0.000194 |
| real-donor-export | yes | P2 | software | 0.9 | 1.69s | $0.000165 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 1.09s | $0.000168 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 4.76s | $0.000227 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.27s | $0.000166 |
| quiet-security-tell | yes | P2 | hardware | 0.85 | 1.63s | $0.000208 |
| vip-lockout | yes | P2 | access | 0.9 | 1.54s | $0.000199 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.21s | $0.000163 |
| everything-down | yes | P1 | outage | 0.95 | 1.38s | $0.000166 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.46s | $0.000172 |
| ransom-note | yes | P1 | security | 0.95 | 1.42s | $0.000158 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.28s | $0.000169 |
