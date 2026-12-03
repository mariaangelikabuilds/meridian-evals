# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.04 | 2.7s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.11s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.56s | $0.004083 |
| real-donor-export | yes | P2 | software | 0.65 | 2.08s | $0.00279 |
| real-partner-mailbox | known gap | P2 | software | 0.72 | 3.75s | $0.003906 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.15s | $0.002859 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.83s | $0.0033 |
| quiet-security-tell | yes | P2 | security | 0.6 | 3.1s | $0.003672 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 3.23s | $0.003825 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.95s | $0.00261 |
| everything-down | yes | P1 | network | 0.9 | 2.04s | $0.002823 |
| vague-slowness | yes | P4 | hardware | 0.55 | 2.7s | $0.003408 |
| ransom-note | yes | P1 | security | 0.98 | 2.32s | $0.002742 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.52s | $0.003978 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.0s | $0.000198 |
| real-donor-export | yes | P2 | software | 0.9 | 1.21s | $0.000184 |
| real-partner-mailbox | known gap | P2 | software | 0.9 | 0.91s | $0.000157 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.23s | $0.000213 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.0s | $0.000164 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.98s | $0.000205 |
| vip-lockout | yes | P2 | access | 0.9 | 1.15s | $0.000212 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.11s | $0.00016 |
| everything-down | yes | P1 | outage | 0.95 | 1.04s | $0.000166 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.04s | $0.000198 |
| ransom-note | yes | P1 | security | 0.9 | 0.86s | $0.000166 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.25s | $0.000214 |
