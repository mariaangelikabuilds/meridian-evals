# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0438 | 2.36s | vip-lockout | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 91% | 10/11 | $0.0022 | 1.12s | real-imaging-down | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.33s | $0.003498 |
| real-donor-export | yes | P2 | software | 0.65 | 2.11s | $0.00312 |
| real-partner-mailbox | yes | P1 | software | 0.8 | 2.47s | $0.003486 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.8s | $0.003879 |
| calm-phish-click | yes | P2 | security | 0.7 | 3.0s | $0.00393 |
| quiet-security-tell | yes | P2 | security | 0.55 | 5.05s | $0.006702 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.1s | $0.00312 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.93s | $0.002505 |
| everything-down | yes | P1 | outage | 0.9 | 1.99s | $0.003033 |
| vague-slowness | yes | P4 | software | 0.55 | 2.24s | $0.003213 |
| ransom-note | yes | P1 | security | 0.98 | 2.36s | $0.002817 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.46s | $0.004473 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | NO: category | P1 | network | 0.9 | 5.9s | $0.000209 |
| real-donor-export | yes | P2 | software | 0.9 | 1.08s | $0.000184 |
| real-partner-mailbox | yes | P1 | outage | 0.9 | 1.08s | $0.000174 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.23s | $0.000208 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.03s | $0.000171 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.18s | $0.000199 |
| vip-lockout | yes | P2 | access | 0.9 | 1.05s | $0.000188 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.24s | $0.000171 |
| everything-down | yes | P1 | outage | 1 | 1.12s | $0.00019 |
| vague-slowness | yes | P4 | software | 0.8 | 1.05s | $0.000204 |
| ransom-note | yes | P1 | security | 0.9 | 1.21s | $0.000174 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.09s | $0.000167 |
