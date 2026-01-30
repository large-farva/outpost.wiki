This page describes how system updates are expected to work on Outpost, what changes when you update, and what does not.

The intent is to set clear expectations and avoid confusion around update behavior, rollbacks, and state.

## Overview

Outpost follows the standard Fedora Kinoite update model.

At a high level:

* System updates are **image-based**
* Updates are applied as a new deployment
* The running system is not modified in place
* A reboot is required to switch to the updated system

This model prioritizes predictability and recoverability over live mutation.

## rpm-ostree Updates

System updates are delivered via `rpm-ostree`.

When you run:

```sh
rpm-ostree upgrade
```

The following happens:

* A new system image is downloaded
* Changes are staged as a new deployment
* The currently running system remains unchanged

No system files are modified until the next boot.

## Reboot and Rollback

After an update:

* A reboot is required to activate the new deployment
* The previous deployment is retained
* You can roll back if something goes wrong

This makes updates low-risk compared to in-place package upgrades.

## Automatic Updates

Fedora Kinoite supports automatic background updates.

Depending on configuration:

* Updates may be downloaded automatically
* Activation still requires a reboot

Outpost does not introduce custom update daemons or override Fedora defaults.

## Flatpak Updates

Flatpak applications are updated independently from the base system.

Key points:

* Flatpaks can be updated while the system is running
* System and user Flatpaks are handled separately
* Flatpak updates do not require a reboot

Flatpak state lives outside the immutable system image.

## User State and Persistence

Updates do **not** affect:

* User home directories
* User Flatpak installations
* NSS databases
* CAC-related user state

This separation is intentional. Updating the OS should not reset user configuration.

## The `update` Helper

Outpost includes a small helper command named `update`.

At a high level, it:

* Runs `rpm-ostree upgrade`
* Updates Flatpak applications
* Updates Homebrew packages if present

It does not replace standard tools. It exists to provide a single, predictable entry point for routine updates.

## What Updates Can Change

System updates may change:

* Kernel versions
* System libraries
* Desktop environment components
* CAC middleware versions
* Firefox versions

These changes only take effect after reboot.

## What Updates Should Not Change

System updates should not:

* Modify user data
* Remove user-installed Flatpaks
* Reset Firefox profiles
* Require reconfiguration of CAC support

If an update violates these expectations, it should be treated as a bug.
