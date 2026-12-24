# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0415 | 2.25s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 0.98s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.72 | 5.32s | $0.006978 |
| real-donor-export | yes | P2 | software | 0.65 | 1.82s | $0.002775 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.61s | $0.003636 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.17s | $0.002964 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.25s | $0.003105 |
| quiet-security-tell | yes | P2 | security | 0.6 | 3.42s | $0.004287 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.38s | $0.003195 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.65s | $0.00267 |
| everything-down | yes | P1 | network | 0.9 | 1.54s | $0.002403 |
| vague-slowness | yes | P4 | software | 0.6 | 1.77s | $0.002568 |
| ransom-note | yes | P1 | security | 0.98 | 1.85s | $0.002712 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.1s | $0.004173 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.27s | $0.00019 |
| real-donor-export | yes | P2 | software | 0.9 | 0.95s | $0.000195 |
| real-partner-mailbox | known gap | P2 | software | 0.9 | 0.82s | $0.000173 |
| real-night-kiosk | yes | P2 | hardware | 0.8 | 1.16s | $0.000221 |
| calm-phish-click | yes | P2 | security | 0.8 | 0.93s | $0.000184 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.98s | $0.000207 |
| vip-lockout | yes | P2 | access | 0.9 | 0.94s | $0.000202 |
| routine-onboarding | yes | P4 | request | 0.95 | 2.15s | $0.000171 |
| everything-down | yes | P1 | outage | 0.95 | 1.41s | $0.000198 |
| vague-slowness | yes | P3 | hardware | 0.7 | 0.88s | $0.000199 |
| ransom-note | yes | P1 | security | 0.9 | 0.88s | $0.00016 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.53s | $0.000183 |
