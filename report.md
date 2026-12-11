# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0414 | 2.32s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.32s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.72 | 2.56s | $0.003543 |
| real-donor-export | yes | P2 | software | 0.65 | 1.84s | $0.00312 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.73s | $0.003891 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.0s | $0.004254 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.32s | $0.003225 |
| quiet-security-tell | yes | P2 | security | 0.55 | 4.17s | $0.005667 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.13s | $0.003105 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.8s | $0.00267 |
| everything-down | yes | P1 | outage | 0.9 | 1.57s | $0.002508 |
| vague-slowness | yes | P4 | software | 0.6 | 1.93s | $0.002793 |
| ransom-note | yes | P1 | security | 0.98 | 1.85s | $0.002502 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.94s | $0.004158 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.22s | $0.000222 |
| real-donor-export | yes | P2 | software | 0.9 | 1.32s | $0.000192 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.28s | $0.000194 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.22s | $0.000182 |
| calm-phish-click | yes | P2 | security | 0.9 | 3.25s | $0.000192 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 2.15s | $0.000242 |
| vip-lockout | yes | P2 | access | 0.9 | 1.2s | $0.000172 |
| routine-onboarding | yes | P4 | request | 0.9 | 1.56s | $0.00017 |
| everything-down | yes | P1 | outage | 0.95 | 1.32s | $0.000176 |
| vague-slowness | yes | P4 | hardware | 0.8 | 1.35s | $0.000178 |
| ransom-note | yes | P1 | security | 0.9 | 1.13s | $0.000176 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.19s | $0.000186 |
