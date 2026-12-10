---
title: Security Disclosures - 2026-12
---

## OIDC auto user creation config is never enforced
During the rewrite the `OIDC__ENABLE_USER_CREATION` is never read, an attacker with access to the OIDC provider can sign-up even if user creation has been disabled

Only affects users who use OIDC and have disabled user creation.

Fixed by adding back the check.

- affected versions: `>= 1.0.0, <= 1.1.2`
- patched versions: `>=1.1.3`
- cwe: `CWE-862`
- cve: `-`
- score: `4.3/10`
- credit:
    - [@adityasunny06help-coder](https://github.com/adityasunny06help-coder) (reporter)
- more info: <https://github.com/enchant97/note-mark/security/advisories/GHSA-hp26-vc89-97xp>
