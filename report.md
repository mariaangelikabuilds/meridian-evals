# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0421 | 2.37s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.09s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.18s | $0.003303 |
| real-donor-export | yes | P2 | software | 0.7 | 2.37s | $0.00321 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.45s | $0.003396 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.96s | $0.004074 |
| calm-phish-click | yes | P2 | security | 0.75 | 4.05s | $0.00465 |
| quiet-security-tell | yes | P2 | security | 0.55 | 4.81s | $0.005652 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 1.94s | $0.002955 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.86s | $0.0027 |
| everything-down | yes | P1 | outage | 0.9 | 1.5s | $0.002478 |
| vague-slowness | yes | P4 | software | 0.55 | 2.33s | $0.003153 |
| ransom-note | yes | P1 | security | 0.98 | 2.07s | $0.002577 |
| after-hours-badge | yes | P2 | security | 0.75 | 3.33s | $0.003978 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.97s | $0.000207 |
| real-donor-export | yes | P1 | software | 0.9 | 1.17s | $0.000184 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.09s | $0.000202 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.14s | $0.000237 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.96s | $0.00018 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.07s | $0.0002 |
| vip-lockout | yes | P2 | access | 0.9 | 1.1s | $0.000183 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.05s | $0.000179 |
| everything-down | yes | P1 | outage | 0.95 | 1.07s | $0.000182 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.05s | $0.000183 |
| ransom-note | yes | P1 | security | 0.9 | 0.91s | $0.000163 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.37s | $0.000194 |
