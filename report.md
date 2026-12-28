# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.043 | 2.23s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0024 | 1.09s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.23s | $0.003678 |
| real-donor-export | yes | P2 | software | 0.65 | 1.87s | $0.00279 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.16s | $0.003321 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.99s | $0.003969 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.48s | $0.003585 |
| quiet-security-tell | yes | P2 | security | 0.6 | 5.2s | $0.006522 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.29s | $0.00333 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.67s | $0.002745 |
| everything-down | yes | P1 | network | 0.88 | 1.86s | $0.002778 |
| vague-slowness | yes | P4 | software | 0.6 | 1.75s | $0.002823 |
| ransom-note | yes | P1 | security | 0.98 | 2.09s | $0.002892 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.31s | $0.004533 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.84s | $0.000223 |
| real-donor-export | yes | P2 | software | 0.9 | 0.94s | $0.000187 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 1.17s | $0.000211 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.4s | $0.000229 |
| calm-phish-click | yes | P2 | security | 0.8 | 0.9s | $0.000187 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.03s | $0.0002 |
| vip-lockout | yes | P2 | access | 0.9 | 1.09s | $0.000196 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.07s | $0.00015 |
| everything-down | yes | P1 | outage | 1 | 1.19s | $0.00018 |
| vague-slowness | yes | P4 | hardware | 0.7 | 1.29s | $0.000233 |
| ransom-note | yes | P1 | security | 1 | 1.03s | $0.000168 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.93s | $0.000193 |
