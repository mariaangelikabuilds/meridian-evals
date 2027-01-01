# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.044 | 2.34s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 0.99s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.72 | 3.22s | $0.004593 |
| real-donor-export | yes | P2 | software | 0.7 | 2.11s | $0.00285 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.11s | $0.003546 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.03s | $0.004074 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.55s | $0.00348 |
| quiet-security-tell | yes | P2 | security | 0.62 | 5.91s | $0.007332 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.34s | $0.003255 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.65s | $0.00255 |
| everything-down | yes | P1 | outage | 0.9 | 1.87s | $0.002688 |
| vague-slowness | yes | P4 | software | 0.55 | 2.15s | $0.002973 |
| ransom-note | yes | P1 | security | 0.98 | 2.13s | $0.002877 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.94s | $0.003753 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.37s | $0.000212 |
| real-donor-export | yes | P2 | software | 0.9 | 0.97s | $0.000182 |
| real-partner-mailbox | yes | P1 | software | 0.9 | 1.02s | $0.000173 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.12s | $0.000216 |
| calm-phish-click | yes | P2 | security | 0.8 | 1.22s | $0.00018 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.11s | $0.000189 |
| vip-lockout | yes | P2 | access | 0.9 | 0.96s | $0.000169 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.87s | $0.000134 |
| everything-down | yes | P1 | outage | 0.95 | 0.94s | $0.000174 |
| vague-slowness | yes | P3 | software | 0.7 | 0.99s | $0.000178 |
| ransom-note | yes | P1 | security | 0.9 | 0.87s | $0.000172 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.96s | $0.000174 |
