# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0388 | 2.36s | vip-lockout, everything-down | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 0.93s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.36s | $0.003408 |
| real-donor-export | yes | P2 | software | 0.7 | 2.12s | $0.003135 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.34s | $0.003246 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.43s | $0.003429 |
| calm-phish-click | yes | P2 | security | 0.75 | 3.12s | $0.0039 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.81s | $0.006192 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.01s | $0.002895 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.78s | $0.002685 |
| everything-down | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| vague-slowness | yes | P4 | software | 0.55 | 2.53s | $0.003108 |
| ransom-note | yes | P1 | security | 0.98 | 1.82s | $0.002712 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.08s | $0.004068 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.12s | $0.000188 |
| real-donor-export | yes | P1 | software | 0.9 | 1.01s | $0.000198 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 0.89s | $0.00019 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.14s | $0.000221 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.79s | $0.000171 |
| quiet-security-tell | yes | P2 | hardware | 0.75 | 0.95s | $0.00022 |
| vip-lockout | yes | P2 | access | 0.9 | 0.84s | $0.000166 |
| routine-onboarding | yes | P4 | request | 0.9 | 1.22s | $0.000147 |
| everything-down | yes | P1 | outage | 1 | 0.88s | $0.000187 |
| vague-slowness | yes | P3 | hardware | 0.7 | 0.87s | $0.000169 |
| ransom-note | yes | P1 | security | 0.95 | 0.87s | $0.000168 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.93s | $0.000183 |
