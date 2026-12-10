# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0422 | 2.28s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.39s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.23s | $0.003588 |
| real-donor-export | yes | P2 | software | 0.65 | 2.16s | $0.002985 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.28s | $0.003516 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 2.64s | $0.003579 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.76s | $0.00378 |
| quiet-security-tell | yes | P2 | security | 0.55 | 4.88s | $0.006612 |
| vip-lockout | NO: min_severity | P3 | access | 0.72 | 6.0s | $0.00336 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.58s | $0.002475 |
| everything-down | yes | P1 | network | 0.9 | 1.96s | $0.002688 |
| vague-slowness | yes | P4 | software | 0.55 | 2.14s | $0.002808 |
| ransom-note | yes | P1 | security | 0.98 | 2.21s | $0.002832 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.84s | $0.004008 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.26s | $0.000191 |
| real-donor-export | yes | P2 | software | 0.9 | 1.15s | $0.000173 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 1.14s | $0.000173 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.39s | $0.000211 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.31s | $0.000176 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.57s | $0.000229 |
| vip-lockout | yes | P2 | access | 0.9 | 1.47s | $0.000191 |
| routine-onboarding | yes | P4 | request | 0.9 | 2.65s | $0.000181 |
| everything-down | yes | P1 | outage | 0.95 | 1.13s | $0.000184 |
| vague-slowness | yes | P4 | hardware | 0.7 | 1.89s | $0.000198 |
| ransom-note | yes | P1 | security | 0.95 | 1.07s | $0.000156 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.11s | $0.000196 |
