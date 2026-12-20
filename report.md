# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0407 | 2.12s | calm-phish-click, vip-lockout | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 91% | 10/11 | $0.0022 | 1.01s | real-imaging-down | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.62 | 4.45s | $0.006123 |
| real-donor-export | yes | P2 | software | 0.7 | 3.26s | $0.00348 |
| real-partner-mailbox | yes | P1 | software | 0.75 | 2.07s | $0.003171 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.72s | $0.003564 |
| calm-phish-click | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| quiet-security-tell | yes | P2 | security | 0.6 | 3.76s | $0.005532 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.1s | $0.00312 |
| routine-onboarding | yes | P4 | access | 0.9 | 2.12s | $0.00303 |
| everything-down | yes | P1 | network | 0.88 | 1.83s | $0.002703 |
| vague-slowness | yes | P4 | software | 0.6 | 2.11s | $0.002883 |
| ransom-note | yes | P1 | security | 0.98 | 2.09s | $0.002952 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.0s | $0.004158 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | NO: category | P1 | network | 0.9 | 2.19s | $0.00017 |
| real-donor-export | yes | P1 | software | 0.9 | 1.01s | $0.00017 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.0s | $0.000157 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.15s | $0.000264 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.01s | $0.000168 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.33s | $0.000224 |
| vip-lockout | yes | P2 | access | 0.9 | 0.99s | $0.000178 |
| routine-onboarding | yes | P4 | request | 0.9 | 0.89s | $0.00016 |
| everything-down | yes | P1 | outage | 0.95 | 0.95s | $0.000171 |
| vague-slowness | yes | P3 | hardware | 0.8 | 0.99s | $0.000175 |
| ransom-note | yes | P1 | security | 0.95 | 1.02s | $0.000195 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.9s | $0.000172 |
