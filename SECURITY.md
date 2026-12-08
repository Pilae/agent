# Security policy

## Report a vulnerability

Write to **[security@pilae.com](mailto:security@pilae.com)**. Do not open a public issue, pull request or discussion
about a vulnerability.

Include what you can of:

- the affected version (`pilae version`) and the operating system and architecture of the server;
- the component: the `pilae` binary, `install.sh`, `get.pilae.com`, a release asset of this repository, or another
  Pilae service;
- the steps to reproduce, and what an attacker gains;
- whether you have shared the finding with anyone else.

Never include a connect token, a password or other credentials of a real workspace in the report.

## What happens next

- We confirm that we received the report and keep you informed until it is resolved.
- A fix ships as a new version; a published release is never modified. A version that must not be used is withdrawn:
  its release title ends with ` (withdrawn)`, and connected servers move off it through Pilae's rollouts.
- Please keep the details private until a fixed version is released and we have agreed on a disclosure date with you.
  With your agreement, we credit you in the release notes.

## Scope

| In scope | Where to report |
|---|---|
| The `pilae` binary and its systemd units, `install.sh`, `get.pilae.com`, the assets and `SHA256SUMS` of this repository's releases | security@pilae.com |
| Other Pilae services (the console, the API, the hub, the relays) | security@pilae.com |
| Apps installed by Pilae (their own code) | The app's upstream project; tell us too when Pilae's packaging of the app is at fault |

## Supported versions

Fixes go into a new version, never into an old one. Use the newest stable release (GitHub's "latest" of this
repository); connected servers are moved to it by Pilae.

## A download that does not match

If an archive does not match its release's `SHA256SUMS`, or `SHA256SUMS` does not match the release index (see
[Check a download by hand](README.md#check-a-download-by-hand)), do not install it and report it to
security@pilae.com.
