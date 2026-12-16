# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0422 | 2.16s | vip-lockout | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0021 | 1.3s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.42s | $0.003468 |
| real-donor-export | yes | P2 | software | 0.65 | 2.0s | $0.002985 |
| real-partner-mailbox | yes | P1 | software | 0.8 | 1.84s | $0.002916 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.5s | $0.004269 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.64s | $0.003255 |
| quiet-security-tell | yes | P2 | security | 0.6 | 5.59s | $0.006642 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 1.98s | $0.00324 |
| routine-onboarding | yes | P4 | access | 0.9 | 2.0s | $0.00303 |
| everything-down | yes | P1 | outage | 0.9 | 1.75s | $0.002823 |
| vague-slowness | yes | P4 | software | 0.55 | 2.26s | $0.003138 |
| ransom-note | yes | P1 | security | 0.98 | 1.93s | $0.002892 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.16s | $0.003573 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 6.9s | $0.00019 |
| real-donor-export | yes | P1 | software | 0.9 | 1.98s | $0.000158 |
| real-partner-mailbox | known gap | P2 | software | 0.9 | 1.3s | $0.000194 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.99s | $0.000198 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.08s | $0.000198 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.26s | $0.000186 |
| vip-lockout | yes | P2 | access | 0.9 | 0.97s | $0.000169 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.98s | $0.000141 |
| everything-down | yes | P1 | outage | 0.9 | 1.63s | $0.000184 |
| vague-slowness | yes | P4 | hardware | 0.8 | 1.23s | $0.000196 |
| ransom-note | yes | P1 | security | 0.95 | 1.94s | $0.000166 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.17s | $0.000166 |
