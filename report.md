# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0428 | 2.4s | vip-lockout | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 0.9s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.53s | $0.003618 |
| real-donor-export | yes | P2 | software | 0.65 | 2.1s | $0.002925 |
| real-partner-mailbox | yes | P1 | software | 0.75 | 1.94s | $0.003246 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 3.06s | $0.004374 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.4s | $0.0033 |
| quiet-security-tell | yes | P2 | security | 0.55 | 5.25s | $0.007197 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.13s | $0.00303 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.55s | $0.00255 |
| everything-down | yes | P1 | network | 0.9 | 1.8s | $0.002628 |
| vague-slowness | yes | P4 | hardware | 0.55 | 2.56s | $0.003633 |
| ransom-note | yes | P1 | security | 0.98 | 1.55s | $0.002502 |
| after-hours-badge | yes | P2 | security | 0.6 | 2.61s | $0.003843 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.68s | $0.000188 |
| real-donor-export | yes | P1 | software | 0.9 | 0.79s | $0.00017 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 0.86s | $0.000186 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.06s | $0.000211 |
| calm-phish-click | yes | P2 | security | 0.8 | 0.86s | $0.000195 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 0.92s | $0.000204 |
| vip-lockout | yes | P2 | access | 0.9 | 0.9s | $0.000185 |
| routine-onboarding | yes | P4 | request | 0.95 | 0.69s | $0.000146 |
| everything-down | yes | P1 | outage | 1 | 1.02s | $0.000177 |
| vague-slowness | yes | P3 | hardware | 0.7 | 0.98s | $0.000193 |
| ransom-note | yes | P1 | security | 1 | 0.8s | $0.000166 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.87s | $0.000162 |
