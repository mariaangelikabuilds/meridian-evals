# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0391 | 2.56s | real-imaging-down, vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.02s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| real-donor-export | yes | P2 | software | 0.7 | 2.16s | $0.003 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.56s | $0.003516 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 2.61s | $0.003099 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.69s | $0.00327 |
| quiet-security-tell | yes | P2 | security | 0.55 | 5.59s | $0.007197 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.79s | $0.003735 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.77s | $0.00261 |
| everything-down | yes | P1 | network | 0.9 | 1.89s | $0.002598 |
| vague-slowness | yes | P4 | software | 0.55 | 2.53s | $0.003333 |
| ransom-note | yes | P1 | security | 0.98 | 2.12s | $0.002772 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.82s | $0.003978 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.73s | $0.000183 |
| real-donor-export | yes | P2 | software | 0.9 | 1.02s | $0.000178 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 1.12s | $0.000195 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.05s | $0.000214 |
| calm-phish-click | yes | P2 | security | 0.8 | 0.98s | $0.00018 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.96s | $0.000202 |
| vip-lockout | yes | P2 | access | 0.9 | 1.53s | $0.00019 |
| routine-onboarding | yes | P4 | request | 0.9 | 1.57s | $0.000168 |
| everything-down | yes | P1 | outage | 0.95 | 0.88s | $0.000172 |
| vague-slowness | yes | P4 | software | 0.8 | 1.02s | $0.000199 |
| ransom-note | yes | P1 | security | 0.9 | 0.86s | $0.000174 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.81s | $0.000182 |
