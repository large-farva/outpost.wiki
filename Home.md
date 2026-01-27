# Outpost Wiki

Welcome to the Outpost Wiki.

Outpost is a **Fedora Kinoite–based immutable desktop** designed for environments that require **Common Access Card (CAC)** authentication, strong PKI integration, and a clean, professional KDE experience with **minimal post-install configuration**.

This wiki documents how Outpost works, how to use it, and how to troubleshoot the system effectively.

---

## What Is Outpost?

Outpost is:
- An immutable, image-based **Fedora** desktop
- Built with **BlueBuild**
- Focused on **DoD / CAC / PKI** workflows
- Designed to work out of the box with Firefox (RPM) and OpenSC
- Opinionated, but **non-destructive** to user customizations

Outpost is **not**:
- A general-purpose Fedora remix
- A theming experiment
- A Flatpak-only browser environment

## Design Principles
Outpost follows a few core principles:

### Immutable First
All system configuration is done at build time, not by post-install scripts.

### CAC Must "Just Work"
Smart card middleware, PKCS#11, and trust anchors are present by default.

### Professional Defaults
New users get a polished, distro-quality KDE experience.

### Auditability
Certificates, scripts, and configuration are explicit and inspectable.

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
