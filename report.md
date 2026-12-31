# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0428 | 2.58s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.12s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.65 | 2.58s | $0.003918 |
| real-donor-export | yes | P2 | software | 0.7 | 2.7s | $0.003705 |
| real-partner-mailbox | known gap | P2 | software | 0.7 | 2.44s | $0.003591 |
| real-night-kiosk | yes | P3 | hardware | 0.65 | 2.22s | $0.003279 |
| calm-phish-click | yes | P2 | security | 0.75 | 3.61s | $0.003435 |
| quiet-security-tell | yes | P2 | security | 0.55 | 5.36s | $0.006597 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.21s | $0.003165 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.92s | $0.002895 |
| everything-down | yes | P1 | network | 0.9 | 1.62s | $0.002373 |
| vague-slowness | yes | P4 | software | 0.6 | 2.11s | $0.002838 |
| ransom-note | yes | P1 | security | 0.98 | 2.63s | $0.003132 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.66s | $0.003828 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.79s | $0.000201 |
| real-donor-export | yes | P2 | software | 0.9 | 1.17s | $0.000208 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.14s | $0.000184 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.12s | $0.000222 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.12s | $0.000166 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.43s | $0.000197 |
| vip-lockout | yes | P2 | access | 0.9 | 1.11s | $0.000185 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.05s | $0.000178 |
| everything-down | yes | P1 | outage | 0.95 | 0.98s | $0.000155 |
| vague-slowness | yes | P3 | software | 0.8 | 1.12s | $0.000188 |
| ransom-note | yes | P1 | security | 0.95 | 1.15s | $0.000158 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.03s | $0.000191 |
