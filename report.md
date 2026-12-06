# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 82% | 9/11 | $0.0307 | 2.19s | quiet-security-tell, vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 0.97s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.62 | 2.63s | $0.003648 |
| real-donor-export | yes | P2 | software | 0.7 | 1.91s | $0.00288 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.91s | $0.003291 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.5s | $0.003414 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.4s | $0.003 |
| quiet-security-tell | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| vip-lockout | NO: error (no JSON object in model output) | - | - | 0 | 0s | $0 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.83s | $0.00264 |
| everything-down | yes | P1 | outage | 0.9 | 1.55s | $0.002373 |
| vague-slowness | yes | P4 | software | 0.6 | 2.19s | $0.002838 |
| ransom-note | yes | P1 | security | 0.98 | 2.02s | $0.002652 |
| after-hours-badge | yes | P2 | security | 0.75 | 3.0s | $0.003948 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.64s | $0.000244 |
| real-donor-export | yes | P1 | software | 0.9 | 0.93s | $0.000182 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.01s | $0.000168 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.01s | $0.000229 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.97s | $0.000161 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.91s | $0.000204 |
| vip-lockout | yes | P2 | access | 0.9 | 0.94s | $0.000194 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.83s | $0.000134 |
| everything-down | yes | P1 | outage | 1 | 0.88s | $0.000171 |
| vague-slowness | yes | P4 | software | 0.7 | 0.97s | $0.000188 |
| ransom-note | yes | P1 | security | 0.95 | 0.83s | $0.00018 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.21s | $0.000198 |
