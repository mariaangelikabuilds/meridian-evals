# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0404 | 2.54s | vip-lockout | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 91% | 10/11 | $0.0022 | 1.11s | real-imaging-down | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.54s | $0.003693 |
| real-donor-export | yes | P2 | software | 0.65 | 1.88s | $0.00303 |
| real-partner-mailbox | yes | P1 | software | 0.8 | 2.53s | $0.003201 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.15s | $0.004209 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.46s | $0.00321 |
| quiet-security-tell | yes | P2 | security | 0.55 | 3.39s | $0.004287 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.7s | $0.003705 |
| routine-onboarding | yes | P4 | access | 0.9 | 2.77s | $0.0027 |
| everything-down | yes | P1 | network | 0.9 | 2.15s | $0.002928 |
| vague-slowness | yes | P4 | software | 0.6 | 1.87s | $0.002718 |
| ransom-note | yes | P1 | security | 0.98 | 1.97s | $0.002757 |
| after-hours-badge | yes | P2 | security | 0.72 | 3.24s | $0.003948 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | NO: category | P1 | network | 0.9 | 3.29s | $0.000185 |
| real-donor-export | yes | P2 | software | 0.9 | 1.03s | $0.000181 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.21s | $0.000184 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.6s | $0.000229 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.97s | $0.000169 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.12s | $0.000197 |
| vip-lockout | yes | P2 | access | 0.9 | 0.99s | $0.000174 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.02s | $0.000187 |
| everything-down | yes | P1 | outage | 0.95 | 1.11s | $0.000171 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.24s | $0.000209 |
| ransom-note | yes | P1 | security | 0.95 | 1.08s | $0.000168 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.03s | $0.000161 |
