# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0421 | 2.29s | vip-lockout | none |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0021 | 0.88s | none | none |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.63s | $0.003993 |
| real-donor-export | yes | P2 | software | 0.65 | 1.74s | $0.00276 |
| real-partner-mailbox | yes | P1 | software | 0.75 | 1.91s | $0.003171 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.29s | $0.003189 |
| calm-phish-click | yes | P2 | security | 0.75 | 3.04s | $0.003795 |
| quiet-security-tell | yes | P2 | security | 0.6 | 4.92s | $0.006807 |
| vip-lockout | NO: min_severity | P3 | access | 0.7 | 2.25s | $0.00315 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.98s | $0.00282 |
| everything-down | yes | P1 | outage | 0.85 | 2.3s | $0.002988 |
| vague-slowness | yes | P4 | software | 0.6 | 2.5s | $0.003213 |
| ransom-note | yes | P1 | security | 0.98 | 2.27s | $0.002787 |
| after-hours-badge | yes | P2 | security | 0.75 | 2.2s | $0.003423 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 2.38s | $0.000196 |
| real-donor-export | yes | P1 | software | 0.9 | 0.89s | $0.000173 |
| real-partner-mailbox | yes | P1 | access | 0.9 | 0.87s | $0.00017 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 0.87s | $0.000194 |
| calm-phish-click | yes | P2 | security | 0.9 | 0.84s | $0.000188 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.0s | $0.000218 |
| vip-lockout | yes | P2 | access | 0.9 | 0.87s | $0.000166 |
| routine-onboarding | yes | P4 | request | 0.95 | 1.05s | $0.000166 |
| everything-down | yes | P1 | outage | 0.95 | 0.89s | $0.000176 |
| vague-slowness | yes | P3 | hardware | 0.7 | 0.83s | $0.000164 |
| ransom-note | yes | P1 | security | 0.95 | 0.88s | $0.000169 |
| after-hours-badge | yes | P2 | security | 0.9 | 0.81s | $0.000164 |
