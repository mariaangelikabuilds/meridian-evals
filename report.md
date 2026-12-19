# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0433 | 2.67s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.15s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.67s | $0.003468 |
| real-donor-export | yes | P2 | software | 0.65 | 1.99s | $0.003 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.76s | $0.003801 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.36s | $0.004434 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.71s | $0.00327 |
| quiet-security-tell | yes | P2 | security | 0.65 | 5.41s | $0.006357 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.36s | $0.00309 |
| routine-onboarding | yes | P4 | access | 0.9 | 2.13s | $0.002895 |
| everything-down | yes | P1 | outage | 0.9 | 2.25s | $0.002943 |
| vague-slowness | yes | P4 | software | 0.6 | 2.59s | $0.003363 |
| ransom-note | yes | P1 | security | 0.98 | 2.36s | $0.002667 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.89s | $0.003963 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.87s | $0.000202 |
| real-donor-export | yes | P2 | software | 0.9 | 1.16s | $0.00019 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 0.99s | $0.000179 |
| real-night-kiosk | yes | P2 | software | 0.9 | 1.35s | $0.000216 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.1s | $0.000176 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.23s | $0.000228 |
| vip-lockout | yes | P2 | access | 0.9 | 1.15s | $0.00019 |
| routine-onboarding | yes | P4 | request | 0.9 | 0.97s | $0.000158 |
| everything-down | yes | P1 | outage | 0.9 | 1.28s | $0.000174 |
| vague-slowness | yes | P4 | hardware | 0.7 | 1.12s | $0.000186 |
| ransom-note | yes | P1 | security | 0.95 | 1.02s | $0.000176 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.9s | $0.000164 |
