# Security Policy

This policy covers every Gumlark repository that has no `SECURITY.md` of its
own.

## Supported versions

For the games at [blipit.net](https://blipit.net) and
[verticopolis.com](https://verticopolis.com), the live build is the only
supported version. For the packages, the latest release is supported. Please confirm an issue
reproduces there before reporting.

## Reporting a vulnerability

**Please do not open a public issue for a security vulnerability.** Public
issues are visible to everyone and can put players at risk before a fix ships.

Report it privately through GitHub's Private Vulnerability Reporting on the
repository it affects:

- [BlipIt Baseball Legends (gumlark/blipit-legends)](https://github.com/gumlark/blipit-legends/security/advisories/new)
- [Verticopolis (gumlark/verticopolis-web)](https://github.com/gumlark/verticopolis-web/security/advisories/new)
- [The Verticopolis engine (gumlark/verticopolis-engine)](https://github.com/gumlark/verticopolis-engine/security/advisories/new)
- [The Verticopolis components (gumlark/verticopolis-components)](https://github.com/gumlark/verticopolis-components/security/advisories/new)

No GitHub account, or is it about something else of ours, such as the storage
package or gumlark.com? Email [security@gumlark.com](mailto:security@gumlark.com).

Describe the issue, its impact and the steps to reproduce it, with the version
you used. Imported save data (`.vctower` and `.TDT` files) is the main way
untrusted input reaches Verticopolis and its engine, so reports there are
especially welcome.

## What to expect

- We aim to acknowledge a report within a few days.
- We'll keep you updated as we confirm, fix, and release the change.
- With your permission, we're happy to credit you once a fix has shipped.

Thank you for helping keep our games and their players safe.
