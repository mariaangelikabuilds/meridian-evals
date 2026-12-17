# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0421 | 2.31s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.06s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.26s | $0.003498 |
| real-donor-export | yes | P2 | software | 0.65 | 1.92s | $0.003255 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.87s | $0.003396 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 2.31s | $0.003459 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.31s | $0.003615 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.84s | $0.006492 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.39s | $0.00336 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.87s | $0.002775 |
| everything-down | yes | P1 | outage | 0.9 | 1.54s | $0.002703 |
| vague-slowness | yes | P4 | software | 0.55 | 1.79s | $0.002898 |
| ransom-note | yes | P1 | security | 0.98 | 2.04s | $0.002742 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.45s | $0.003873 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.34s | $0.000185 |
| real-donor-export | yes | P1 | software | 0.9 | 1.06s | $0.000189 |
| real-partner-mailbox | yes | P1 | software | 0.9 | 1.07s | $0.000186 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.22s | $0.000198 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.32s | $0.000185 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.99s | $0.000218 |
| vip-lockout | yes | P2 | access | 0.9 | 1.13s | $0.000207 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.91s | $0.000179 |
| everything-down | yes | P1 | outage | 0.9 | 0.96s | $0.000192 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.05s | $0.00017 |
| ransom-note | yes | P1 | security | 0.95 | 0.87s | $0.000166 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.79s | $0.00017 |
