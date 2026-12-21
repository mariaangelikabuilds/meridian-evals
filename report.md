# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0442 | 2.29s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 1.15s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.7 | 4.52s | $0.006408 |
| real-donor-export | yes | P2 | software | 0.65 | 2.1s | $0.002985 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.29s | $0.003156 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.96s | $0.003864 |
| calm-phish-click | yes | P2 | security | 0.75 | 3.13s | $0.00375 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.96s | $0.006672 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 1.98s | $0.0027 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.98s | $0.00273 |
| everything-down | yes | P1 | outage | 0.9 | 1.82s | $0.002688 |
| vague-slowness | yes | P4 | software | 0.55 | 1.95s | $0.002793 |
| ransom-note | yes | P1 | security | 0.98 | 2.02s | $0.002667 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.64s | $0.003738 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.58s | $0.000217 |
| real-donor-export | yes | P2 | software | 0.9 | 1.79s | $0.00019 |
| real-partner-mailbox | known gap | P2 | software | 0.9 | 1.06s | $0.000181 |
| real-night-kiosk | yes | P2 | hardware | 0.85 | 1.06s | $0.000226 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.06s | $0.000171 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.17s | $0.000208 |
| vip-lockout | yes | P2 | access | 0.9 | 1.28s | $0.000201 |
| routine-onboarding | yes | P4 | request | 1 | 1.15s | $0.000163 |
| everything-down | yes | P1 | outage | 0.95 | 1.03s | $0.000188 |
| vague-slowness | yes | P4 | software | 0.8 | 0.96s | $0.000167 |
| ransom-note | yes | P1 | security | 0.95 | 1.16s | $0.000166 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.04s | $0.000191 |
