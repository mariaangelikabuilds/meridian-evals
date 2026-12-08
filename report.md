# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0407 | 2.58s | vip-lockout, ransom-note | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.41s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P2 | outage | 0.65 | 4.32s | $0.005898 |
| real-donor-export | yes | P2 | software | 0.6 | 2.58s | $0.00348 |
| real-partner-mailbox | known gap | P2 | software | 0.72 | 2.47s | $0.003066 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.57s | $0.004644 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.81s | $0.004065 |
| quiet-security-tell | yes | P2 | security | 0.55 | 4.27s | $0.003822 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.24s | $0.00324 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.96s | $0.002505 |
| everything-down | yes | P1 | network | 0.9 | 1.66s | $0.002373 |
| vague-slowness | yes | P4 | software | 0.55 | 2.43s | $0.003168 |
| ransom-note | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.81s | $0.004398 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.02s | $0.000186 |
| real-donor-export | yes | P1 | software | 0.9 | 1.24s | $0.000171 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 1.37s | $0.000181 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.8s | $0.000224 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.26s | $0.000164 |
| quiet-security-tell | yes | P2 | hardware | 0.7 | 1.39s | $0.000186 |
| vip-lockout | yes | P2 | access | 0.9 | 2.53s | $0.000174 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.22s | $0.000163 |
| everything-down | yes | P1 | outage | 0.95 | 1.41s | $0.000174 |
| vague-slowness | yes | P4 | software | 0.8 | 1.5s | $0.00019 |
| ransom-note | yes | P1 | security | 0.95 | 1.41s | $0.000198 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.34s | $0.000172 |
