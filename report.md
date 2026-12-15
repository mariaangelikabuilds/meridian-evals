# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0386 | 2.34s | vip-lockout, ransom-note | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 0.99s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.29s | $0.003303 |
| real-donor-export | yes | P2 | software | 0.65 | 2.46s | $0.003255 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.34s | $0.003591 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 2.52s | $0.003639 |
| calm-phish-click | yes | P2 | security | 0.85 | 4.52s | $0.0054 |
| quiet-security-tell | yes | P2 | security | 0.55 | 3.95s | $0.004227 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 1.89s | $0.00297 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.26s | $0.0024 |
| everything-down | yes | P1 | network | 0.88 | 1.73s | $0.002703 |
| vague-slowness | yes | P4 | software | 0.55 | 2.3s | $0.003228 |
| ransom-note | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| after-hours-badge | yes | P2 | security | 0.75 | 3.13s | $0.003873 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 4.94s | $0.00023 |
| real-donor-export | yes | P2 | software | 0.9 | 1.17s | $0.000173 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 0.82s | $0.000168 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 0.99s | $0.000206 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.85s | $0.000171 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.94s | $0.000212 |
| vip-lockout | yes | P2 | access | 0.9 | 1.15s | $0.000204 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.95s | $0.000174 |
| everything-down | yes | P1 | outage | 0.95 | 1.04s | $0.000179 |
| vague-slowness | yes | P3 | software | 0.7 | 1.1s | $0.000174 |
| ransom-note | yes | P1 | security | 0.95 | 0.93s | $0.000163 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.81s | $0.00018 |
