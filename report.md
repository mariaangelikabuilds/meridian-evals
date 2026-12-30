# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.039 | 2.39s | vip-lockout, ransom-note | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 91% | 10/11 | $0.0022 | 1.1s | real-imaging-down | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.31s | $0.003408 |
| real-donor-export | yes | P2 | software | 0.7 | 2.39s | $0.00279 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.28s | $0.003636 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 3.1s | $0.003984 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.42s | $0.003195 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.79s | $0.006462 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.45s | $0.00336 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.69s | $0.00267 |
| everything-down | yes | P1 | network | 0.9 | 1.65s | $0.002463 |
| vague-slowness | yes | P4 | software | 0.55 | 1.87s | $0.002763 |
| ransom-note | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.26s | $0.004248 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | NO: category | P1 | network | 0.9 | 2.72s | $0.000233 |
| real-donor-export | yes | P2 | software | 0.9 | 1.25s | $0.000165 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.03s | $0.000168 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.18s | $0.000216 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.1s | $0.000176 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.09s | $0.000176 |
| vip-lockout | yes | P2 | access | 0.9 | 1.33s | $0.000201 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.98s | $0.000157 |
| everything-down | yes | P1 | outage | 0.95 | 1.01s | $0.000163 |
| vague-slowness | yes | P4 | hardware | 0.8 | 1.42s | $0.000207 |
| ransom-note | yes | P1 | security | 1 | 0.9s | $0.000147 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.03s | $0.000198 |
