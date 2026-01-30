This page documents limitations and non-goals of Outpost.

These are not bugs. They are the result of deliberate design choices, upstream constraints, or tradeoffs that are unlikely to change.

Understanding these limitations helps avoid misdiagnosis and unnecessary troubleshooting.

## Browser Support

* CAC authentication is supported in **Firefox installed as an RPM**.
* Flatpak browsers are not supported for CAC workflows.

Flatpak sandboxing prevents reliable access to system PKCS#11 providers, smart card devices, and host trust configuration. This is a platform limitation, not an Outpost-specific issue.

## Smart Card Readers

* Only **CCID-compatible** smart card readers are supported.
* Readers that require proprietary drivers or vendor middleware are not supported.

If a reader works only with vendor-supplied software on other operating systems, it is unlikely to work on Outpost.

## Proprietary Middleware

Outpost does not include or support:

* CACKey
* CoolKey
* Vendor-specific CAC middleware

OpenSC is the supported and tested provider. Supporting proprietary middleware would undermine reproducibility.

## Flatpak Integration

* Flatpak applications are intentionally isolated from the base system.
* System PKCS#11 providers are not exposed to Flatpak browsers.

This means CAC authentication inside Flatpak browsers is not expected to work.

## Network Environments

* Firefox captive portal detection is disabled by default.
* On hotel, airport, or guest Wi-Fi networks, manual portal login may be required.

This can prevent CAC-enabled sites from loading until the network login is completed.

## Automatic Updates

* System updates are staged and require a reboot to take effect.
* Updates do not apply live to the running system.

This behavior is expected and aligns with the image-based update model.

## Rollback Scope

* Rollback affects only the system image.
* User data, Flatpaks, and configuration are not reverted.

Rollback is not a full system snapshot and should not be treated as one.

## Customization Expectations

* Manual changes to `/usr` are not persistent.
* Heavy customization via package layering is discouraged.

Outpost is intended to be consumed largely as-built, with customization focused at the user level.

## Hardware Variability

* USB hubs, docks, and virtual machines can interfere with reader detection.
* Integrated laptop readers **should** work normally and without issue.

Hardware-related issues are often outside the control of the operating system.
