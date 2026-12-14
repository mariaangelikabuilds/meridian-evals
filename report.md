# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.038 | 2.25s | vip-lockout, ransom-note | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.49s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.41s | $0.003273 |
| real-donor-export | yes | P2 | software | 0.7 | 1.88s | $0.002685 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.25s | $0.003366 |
| real-night-kiosk | yes | P3 | hardware | 0.6 | 3.07s | $0.003624 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.6s | $0.00372 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.38s | $0.005787 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.19s | $0.00303 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.61s | $0.002355 |
| everything-down | yes | P1 | outage | 0.9 | 2.0s | $0.002793 |
| vague-slowness | yes | P4 | software | 0.55 | 2.14s | $0.003033 |
| ransom-note | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.55s | $0.004308 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.96s | $0.000206 |
| real-donor-export | yes | P1 | software | 0.9 | 1.42s | $0.000173 |
| real-partner-mailbox | yes | P1 | software | 0.9 | 2.42s | $0.000192 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.62s | $0.000222 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.14s | $0.000161 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.54s | $0.00022 |
| vip-lockout | yes | P2 | access | 0.9 | 1.32s | $0.000214 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.21s | $0.000166 |
| everything-down | yes | P1 | outage | 0.95 | 1.31s | $0.000187 |
| vague-slowness | yes | P3 | hardware | 0.8 | 1.33s | $0.000193 |
| ransom-note | yes | P1 | security | 1 | 1.86s | $0.000164 |
| after-hours-badge | yes | P2 | security | 0.85 | 1.49s | $0.000199 |
