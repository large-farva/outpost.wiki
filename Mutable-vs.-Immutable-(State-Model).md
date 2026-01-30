This page explains what parts of an Outpost system are expected to change over time and what parts are not.

Understanding this boundary is essential for reasoning about updates, rollbacks, and customization.

## The Basic Idea

Outpost follows the standard Fedora Kinoite state model:

* The **base system** is image-defined and replaced as a unit
* **User and runtime state** lives outside the image

Updates replace the system image. They do not rewrite your machine in place.

## What Is Immutable

The following are considered **immutable**:

* The base OS image
* System packages shipped in the image
* System binaries under `/usr`
* Default configuration shipped by the image

These components:

* Are defined at build time
* Change only when you update to a new image
* Can be rolled back as a unit

## What Is Mutable

The following are **mutable** and persist across updates:

* `/etc` (system configuration)
* `/var` (system state and services)
* User home directories
* Flatpak installations
* NSS databases (Firefox, CAC state)

These areas are not replaced when the system image is updated.

## `/etc` and Configuration Drift

System configuration under `/etc` is writable and persistent.

This allows:

* Local configuration changes
* Hardware-specific overrides
* Administrator customization

However, excessive manual changes can lead to configuration drift and make future debugging harder.

Outpost generally prefers:

* Shipping sane defaults in the image
* Leaving `/etc` for small, intentional overrides

## User State

User state is entirely outside the system image.

This includes:

* Home directories
* Browser profiles
* CAC-related NSS databases
* User-installed Flatpaks

System updates should not reset or interfere with user state.

## What Rollback Affects

Rolling back the system:

* Reverts the base OS image
* Restores the previous kernel and system packages

Rollback does **not** affect:

* `/etc` changes
* `/var` state
* User data
* Flatpak installations

Rollback is a system recovery tool, not a full snapshot restore.

## Customization Guidelines

In general:

* Prefer user-level customization over system modification
* Avoid layering packages into the base image unless necessary
* Treat the system image as replaceable

If a change must survive updates, it should live outside the image.

## Why This Model Is Used

This model provides:

* Predictable updates
* Easy rollback
* Reduced risk of partial upgrades
* Clear separation between system and user state

It trades some flexibility for reliability and debuggability.