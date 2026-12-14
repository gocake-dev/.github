# Security Policy

## Supported Versions

Security fixes and hardening patches are actively maintained for the current minor release line:

| Version | Supported | Notes |
|---|---|---|
| `v0.3.x` | Yes | Active maintenance and security patches |
| `< v0.3.0` | No | Upgrade to the latest `v0.3.x` release |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues, pull requests, or discussions.**

Report suspected vulnerabilities privately using GitHub Security Advisories on the affected repository:

- **Core framework (`gocake-dev/gocake`)**: [Report a vulnerability](https://github.com/gocake-dev/gocake/security/advisories/new) (via the repository **Security** tab)
- **SaaS starter (`gocake-dev/gocake-saas`)**: [Report a vulnerability](https://github.com/gocake-dev/gocake-saas/security/advisories/new) (via the repository **Security** tab)

To help maintainers triage and reproduce the issue quickly, include:

- Affected repository, package, and version/commit
- Description of the attack vector and security impact
- Minimal proof-of-concept, configuration details, or reproduction test

## Response SLA

- **Acknowledgment**: Within **48 hours** of submission
- **Initial triage & severity assessment**: Within **5 business days**
- **Remediation & coordinated disclosure**: Maintainers will work with you on a fix, regression test, and coordinated advisory publication once a patched release is available.
