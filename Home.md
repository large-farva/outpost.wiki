Welcome.

Outpost is a Fedora Kinoite–based immutable desktop image designed for environments that require **Common Access Card (CAC)** authentication and DoD PKI trust out of the box. This wiki exists to document *how Outpost works*, *how to diagnose issues*, and *why certain design decisions were made*.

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

## Design Philosophy
Outpost follows a few core principles:
- **No magic** - behavior should be observable and explainable
- **Clarity over cleverness** - simple solutions are preferred

## Quick Links
- Installation & Rebase → Getting Started
- Updating Outpost → Updating the System
- CAC Not Working? → CAC Troubleshooting
- Desktop & Branding → Desktop & Theming
- Internals & Scripts → Image Internals

## CAC at a Glance
Outpost includes:
- `pcsc-lite`, `pcsc-lite-ccid`
- `opensc` PKCS#11 provider
- System trust anchors for DoD certificates
- Firefox (RPM) with OpenSC auto-registration
- Helper tools like `cac-check`
- See CAC & PKI → Overview for details.

## Updates & Rollbacks
Outpost follows Fedora Atomic update semantics:
- Updates are staged, not applied live
- Rollbacks are always available
- The update command handles:
- Image updates
- Flatpak updates
- Optional user package updates
- See Getting Started → Updating Outpost.

## Who Is This For?
Outpost is intended for:
- Government and contractor environments
- Users who require CAC authentication daily
- Developers who want a secure, immutable workstation
- Anyone who values predictable system behavior

## Issues & Support
If you encounter problems:
- Check FAQ & Known Issues
- Review CAC Troubleshooting
- Open an [issue](https://github.com/large-farva/outpost/issues) on GitHub with logs and details
