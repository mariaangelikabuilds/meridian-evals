# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0437 | 2.58s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0023 | 0.99s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.31s | $0.003723 |
| real-donor-export | yes | P2 | software | 0.65 | 2.0s | $0.00297 |
| real-partner-mailbox | known gap | P2 | software | 0.75 | 2.71s | $0.003666 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.58s | $0.003819 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.66s | $0.003405 |
| quiet-security-tell | yes | P2 | security | 0.6 | 5.46s | $0.007137 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 1.98s | $0.002955 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.88s | $0.00288 |
| everything-down | yes | P1 | network | 0.88 | 1.39s | $0.002673 |
| vague-slowness | yes | P4 | software | 0.6 | 2.12s | $0.002853 |
| ransom-note | yes | P1 | security | 0.98 | 3.05s | $0.003507 |
| after-hours-badge | yes | P2 | security | 0.6 | 3.06s | $0.004158 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.15s | $0.000225 |
| real-donor-export | yes | P2 | software | 0.9 | 0.98s | $0.000168 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 0.8s | $0.000173 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.26s | $0.000235 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.1s | $0.000169 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.91s | $0.0002 |
| vip-lockout | yes | P2 | access | 0.9 | 0.99s | $0.000183 |
| routine-onboarding | yes | P4 | request | 1 | 0.93s | $0.000187 |
| everything-down | yes | P1 | outage | 0.95 | 0.91s | $0.000198 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.16s | $0.000223 |
| ransom-note | yes | P1 | security | 0.95 | 1.51s | $0.000177 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.85s | $0.000166 |
