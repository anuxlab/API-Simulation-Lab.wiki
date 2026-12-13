# Security, Ethics and Safe Use

## Scope

This project studies **availability and abuse resistance** from the *defender's* side.

* **Simulated scenarios (S01–S07)** model attackers as parametric traffic sources hitting *simulated* services. No exploit code, no real targets.
* **Real probe (workflow 08)** runs **only against the bundled mock API on `127.0.0.1`** inside the runner. The "vulnerable" mode exists solely to prove the probe detects planted weaknesses; the "secure" mode shows the fixes.
* **Real load (workflow 10)** targets the same local mock.

## Rules of use

1. **Never** aim `http_load.py`, k6, Locust or the probe at systems you do not own or lack *written* authorisation to test. Unauthorised load testing can be illegal and violates most providers' terms.
2. Do not expose `mock_api/server.py --secure 0` on a public interface. It binds to loopback by default; keep it that way.
3. GitHub-hosted runners are for CI-style workloads. Keep traffic local to the runner; do not use Actions to generate traffic against external hosts, and keep within GitHub's [Actions terms and usage limits](https://docs.github.com/en/actions).
4. If you adapt the scenarios to your own staging environment: use staging, get sign-off, prepare data and clean-up, watch quotas and cost, and have a kill switch.
5. Treat results as *relative evidence about policies*, not as a penetration-test report.

## What the probe checks (OWASP API Security Top 10, 2023 mapping)

| Check | Category | Vulnerable mode | Secure mode |
|---|---|---|---|
| `missing_authentication` | API2 Broken Authentication | 200 without credentials | 401 |
| `broken_object_level_authorization` | API1 BOLA | user1 reads user5's object (200) | 403 |
| `no_login_lockout` | API2 | 20 wrong passwords → all 401 | lockout → 429 |
| `no_rate_limit` | API4 Unrestricted Resource Consumption | n/a (endpoint is rate-limited in both modes by design) | 429s observed |
| `oversized_payload_accepted` | API4 | 2 MiB accepted (200) | 413 |
| `verbose_error_leak` | API8 Security Misconfiguration | stack trace + secret in body | generic error |
| `missing_security_headers` | API8 | none | `nosniff`, `no-store` |
| `server_banner_disclosure` | API8 | `mock-api/1.0 (python)` | `api` |

Measured locally: **7 of 8 checks flag a weakness in vulnerable mode, 0 of 8 in secure mode.**

## Responsible-disclosure mindset

If you use these scenarios to discover a real weakness in a system you own, fix it, add a regression experiment, and — if it is in a third-party product — follow that vendor's coordinated-disclosure process.
