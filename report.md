# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0427 | 2.15s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 91% | 10/11 | $0.0022 | 1.07s | real-imaging-down | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.72 | 3.49s | $0.005043 |
| real-donor-export | yes | P2 | software | 0.65 | 2.11s | $0.00306 |
| real-partner-mailbox | known gap | P2 | software | 0.72 | 2.5s | $0.003816 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.08s | $0.003489 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.62s | $0.003225 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.47s | $0.005952 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.15s | $0.00327 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.76s | $0.002595 |
| everything-down | yes | P1 | outage | 0.9 | 1.89s | $0.002658 |
| vague-slowness | yes | P4 | software | 0.6 | 1.98s | $0.002778 |
| ransom-note | yes | P1 | security | 0.98 | 2.03s | $0.002712 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.12s | $0.004083 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | NO: category | P1 | network | 0.9 | 3.51s | $0.000206 |
| real-donor-export | yes | P1 | software | 0.9 | 0.89s | $0.000166 |
| real-partner-mailbox | known gap | P2 | software | 0.9 | 0.92s | $0.000195 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.07s | $0.000203 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.82s | $0.000174 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.19s | $0.000199 |
| vip-lockout | yes | P2 | access | 0.9 | 1.32s | $0.000196 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.32s | $0.000158 |
| everything-down | yes | P1 | outage | 0.95 | 1.02s | $0.000174 |
| vague-slowness | yes | P4 | software | 0.7 | 0.87s | $0.000167 |
| ransom-note | yes | P1 | security | 0.95 | 1.16s | $0.000168 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.06s | $0.000198 |
