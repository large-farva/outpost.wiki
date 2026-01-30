This page covers practical considerations around smart card reader hardware on Outpost. Many CAC problems attributed to software are ultimately caused by reader behavior, USB topology, or firmware limitations.

The intent here is to set realistic expectations and help identify hardware-related failure modes early.

## CCID Compatibility

Outpost supports **CCID-compatible** smart card readers.

CCID is the standard driver interface used by `pcsc-lite-ccid`. Readers that conform to CCID work without vendor-specific drivers.

Most modern USB CAC readers fall into this category.

If a reader requires proprietary drivers or middleware, it is not supported.

## Verifying Reader Detection

A reader that is physically connected should:

* Appear in `lsusb`
* Be visible to PC/SC
* Be listed by OpenSC

If the reader does not appear at the USB level, higher-level tools will not see it.

## Common Hardware Pitfalls

### USB Hubs and Docks

USB hubs, especially those integrated into docks, are a frequent source of problems.

Issues include:

* Readers not enumerating correctly
* Power delivery problems
* Intermittent disconnects

If you encounter inconsistent behavior, test the reader connected directly to the system.

---

### Virtual Machines

Using CAC readers inside virtual machines adds another layer of complexity.

Common issues:

* USB passthrough not configured correctly
* Reader claimed by the host instead of the guest
* Hotplug events not forwarded

If possible, verify that the reader works on bare metal before debugging VM behavior.

---

### Laptops with Integrated Readers

Some laptops include integrated smart card readers.

These readers:

* May use internal USB connections
* Sometimes require BIOS or firmware settings to be enabled
* Can be disabled at the hardware level

Check firmware settings if an integrated reader does not appear in the OS.

## “Works on Windows”

A reader working on Windows does not guarantee it will work on Linux.

Reasons include:

* Windows-only drivers
* Vendor middleware masking non-CCID behavior
* Different USB handling

Outpost relies on standard Linux drivers and documented interfaces. Unsupported readers are outside the project’s scope.

## Reader LEDs and Indicators

Some readers provide visual feedback:

* Power or activity LEDs
* Card insertion indicators

These can be useful for basic sanity checks, but they do not guarantee higher-level functionality.

## When to Suspect Hardware

Strong indicators of a hardware issue:

* Reader not listed in `lsusb`
* Inconsistent detection across reboots
* Reader works only on certain ports or cables
* CAC works on one machine but never on another

In these cases, focus on hardware and USB topology before debugging software.