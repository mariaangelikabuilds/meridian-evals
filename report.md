# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0421 | 2.3s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 0.86s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.63s | $0.003933 |
| real-donor-export | yes | P2 | software | 0.6 | 1.59s | $0.00261 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.29s | $0.003111 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 3.18s | $0.004329 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.48s | $0.003465 |
| quiet-security-tell | yes | P2 | security | 0.62 | 6.27s | $0.007587 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.35s | $0.003225 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.75s | $0.00252 |
| everything-down | yes | P1 | network | 0.9 | 1.78s | $0.002688 |
| vague-slowness | yes | P4 | software | 0.55 | 2.19s | $0.002898 |
| ransom-note | yes | P1 | security | 0.98 | 1.95s | $0.002502 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.3s | $0.003273 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.69s | $0.000199 |
| real-donor-export | yes | P2 | software | 0.9 | 0.85s | $0.000184 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 0.83s | $0.000163 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.12s | $0.000222 |
| calm-phish-click | yes | P2 | security | 0.8 | 0.84s | $0.000192 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.89s | $0.000197 |
| vip-lockout | yes | P2 | access | 0.9 | 0.95s | $0.000194 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.83s | $0.000174 |
| everything-down | yes | P1 | outage | 0.95 | 0.86s | $0.000164 |
| vague-slowness | yes | P3 | software | 0.8 | 0.88s | $0.000183 |
| ransom-note | yes | P1 | security | 0.95 | 0.67s | $0.000166 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.83s | $0.00018 |
