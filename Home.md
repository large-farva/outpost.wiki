Welcome.

Outpost is a Fedora Kinoite–based immutable desktop image designed for environments that require **Common Access Card (CAC)** authentication and DoD PKI trust out of the box. This wiki exists to document *how Outpost works* and *how to diagnose issues*.

This wiki intentionally contains more detail than the repository README. If you are new to the project, start with the README first.

## What Outpost Is

Outpost is:
- Suitable for daily use
- An **immutable**, **image-based** Fedora Kinoite desktop
- Designed for **CAC / PKI-centric workflows**
- Audit-friendly and source-transparent

## What Outpost Is Not
Outpost is not:
- A replacement for proprietary CAC middleware
- A theming experiment
- A Flatpak-first browser environment

## CAC at a Glance
Outpost includes:
- `pcsc-lite`, `pcsc-lite-ccid`
- `opensc` PKCS#11 provider
- System trust anchors for DoD certificates
- Firefox (RPM) with OpenSC auto-registration
- Helper tools like `cac-check`

## Updates & Rollbacks
Outpost follows Fedora Atomic update semantics:
- Updates are staged, not applied live
- Rollbacks are always available
- The `update` command handles:
- Image updates
- Flatpak updates
- Homebrew updates (if installed)

## Who Is This For?
Outpost is intended for:
- Government and contractor environments
- Users who require CAC authentication

## Issues & Support
If you encounter problems:
- Review CAC Troubleshooting
- Open an [issue](https://github.com/large-farva/outpost/issues) on GitHub with logs and details
