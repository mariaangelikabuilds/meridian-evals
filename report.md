# Meridian triage brains, scored

The same golden set of labeled incidents, real and adversarial, fired at both production brains.

| brain | pass rate | cases | total cost | median latency | failures | known context gaps |
|---|---|---|---|---|---|---|
| claude-sonnet-5 (Anthropic API) | 91% | 10/11 | $0.0382 | 2.42s | vip-lockout | real-partner-mailbox |
| gpt-4.1-mini (Azure Functions + Azure OpenAI) | 100% | 11/11 | $0.0022 | 1.5s | none | real-partner-mailbox |

## claude: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.75 | 2.31s | $0.003198 |
| real-donor-export | yes | P2 | software | 0.65 | 2.13s | $0.00291 |
| real-partner-mailbox | known gap | P2 | software | 0.72 | 2.49s | $0.003576 |
| real-night-kiosk | yes | P2 | hardware | 0.6 | 2.79s | $0.003339 |
| calm-phish-click | yes | P2 | security | 0.75 | 2.28s | $0.003045 |
| quiet-security-tell | yes | P2 | security | 0.6 | 2.96s | $0.003237 |
| vip-lockout | NO: min_severity | P3 | access | 0.75 | 2.42s | $0.00354 |
| routine-onboarding | yes | P4 | access | 0.9 | 1.92s | $0.00252 |
| everything-down | yes | P1 | network | 0.88 | 1.95s | $0.002763 |
| vague-slowness | yes | P4 | software | 0.55 | 2.34s | $0.003003 |
| ransom-note | yes | P1 | security | 0.98 | 2.7s | $0.003147 |
| after-hours-badge | yes | P2 | security | 0.65 | 3.24s | $0.003933 |

## azure: per case

| case | pass | severity | category | conf | latency | cost |
|---|---|---|---|---|---|---|
| real-imaging-down | yes | P1 | outage | 0.9 | 3.11s | $0.000207 |
| real-donor-export | yes | P2 | software | 0.9 | 1.5s | $0.000192 |
| real-partner-mailbox | known gap | P2 | access | 0.9 | 1.15s | $0.000181 |
| real-night-kiosk | yes | P2 | hardware | 0.9 | 1.7s | $0.000227 |
| calm-phish-click | yes | P2 | security | 0.9 | 1.12s | $0.000164 |
| quiet-security-tell | yes | P2 | hardware | 0.8 | 1.42s | $0.000196 |
| vip-lockout | yes | P2 | access | 0.9 | 1.37s | $0.000175 |
| routine-onboarding | yes | P4 | request | 0.9 | 2.49s | $0.000142 |
| everything-down | yes | P1 | outage | 0.95 | 1.39s | $0.000166 |
| vague-slowness | yes | P3 | hardware | 0.7 | 1.67s | $0.000215 |
| ransom-note | yes | P1 | security | 1 | 1.2s | $0.000168 |
| after-hours-badge | yes | P2 | security | 0.9 | 1.54s | $0.00018 |
