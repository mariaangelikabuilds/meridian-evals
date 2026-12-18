# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0409 | 2.55s | vip-lockout, everything-down | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.26s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.4s | $0.003303 |
| real-donor-export | yes | P2 | software | 0.65 | 2.15s | $0.003045 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.63s | $0.003516 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.55s | $0.003579 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.71s | $0.00342 |
| quiet-security-tell | yes | P2 | security | 0.55 | 5.09s | $0.006792 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.56s | $0.00369 |
| routine-onboarding | yes | P4 | access | 0.9 | 2.11s | $0.00294 |
| everything-down | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| vague-slowness | yes | P4 | software | 0.55 | 2.34s | $0.003513 |
| ransom-note | yes | P1 | security | 0.98 | 1.83s | $0.002727 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.06s | $0.004398 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.73s | $0.000214 |
| real-donor-export | yes | P1 | software | 0.9 | 1.16s | $0.000189 |
| real-partner-mailbox | known gap | P2 | software | 0.9 | 1.37s | $0.00021 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.42s | $0.000214 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.26s | $0.000171 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.45s | $0.000216 |
| vip-lockout | yes | P2 | access | 0.9 | 1.37s | $0.000196 |
| routine-onboarding | yes | P4 | request | 1 | 1.08s | $0.000174 |
| everything-down | yes | P1 | outage | 0.95 | 1.1s | $0.000158 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.26s | $0.000215 |
| ransom-note | yes | P1 | security | 1 | 0.97s | $0.00016 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.14s | $0.000167 |
