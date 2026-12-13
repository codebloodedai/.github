# Security Policy

This policy covers every CodeBloodedAI repository unless a repo ships its own `SECURITY.md`.

## Reporting a vulnerability

**Do not open a public issue, discussion or PR for a security vulnerability.**

Report it privately through GitHub:

1. Go to the affected repository's **Security** tab.
2. Click **Report a vulnerability**.
3. Include:
   - the affected repo and version or commit
   - what an attacker can do (impact)
   - steps or a proof of concept to reproduce
   - any suggested fix

## What to expect

| Step | Target |
| --- | --- |
| Acknowledgment | within 48 hours |
| Initial assessment and severity | within 7 days |
| Fix or mitigation plan | within 30 days for high and critical issues |
| Public disclosure | after a fix ships, coordinated with you |

You'll get credit in the advisory and release notes unless you'd rather stay anonymous.

## Supported versions

Security fixes go into the latest release of each project. Older versions are not patched unless the project's own `SECURITY.md` says otherwise.

## Scope

In scope: code in CodeBloodedAI repositories, including install scripts, hooks and workflows.

Out of scope: vulnerabilities in third-party dependencies (report those upstream; tell us if we ship an affected version), findings from automated scanners with no demonstrated impact, and social engineering.

## Safe harbor

We won't pursue action against good-faith research that follows this policy, avoids privacy violations and data destruction, and gives us reasonable time to fix the issue before disclosure.
