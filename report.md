# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0394 | 2.44s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.38s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.57s | $0.003378 |
| real-donor-export | yes | P2 | software | 0.65 | 2.02s | $0.00309 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.44s | $0.003576 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.75s | $0.003759 |
| calm-phish-click | yes | P2 | security | 0.75 | 3.16s | $0.00387 |
| quiet-security-tell | yes | P2 | security | 0.65 | 4.98s | $0.006552 |
| vip-lockout | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.93s | $0.00267 |
| everything-down | yes | P1 | network | 0.9 | 1.59s | $0.002388 |
| vague-slowness | yes | P4 | hardware | 0.5 | 2.26s | $0.003153 |
| ransom-note | yes | P1 | security | 0.98 | 2.38s | $0.002982 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.05s | $0.003933 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.13s | $0.000178 |
| real-donor-export | yes | P2 | software | 0.9 | 1.38s | $0.000195 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.48s | $0.000173 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 3.54s | $0.000195 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.07s | $0.000164 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.05s | $0.000199 |
| vip-lockout | yes | P2 | access | 0.9 | 1.99s | $0.000161 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.11s | $0.000139 |
| everything-down | yes | P1 | outage | 0.9 | 1.1s | $0.000193 |
| vague-slowness | yes | P4 | hardware | 0.7 | 1.24s | $0.000199 |
| ransom-note | yes | P1 | security | 0.95 | 1.6s | $0.000208 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.13s | $0.00019 |
