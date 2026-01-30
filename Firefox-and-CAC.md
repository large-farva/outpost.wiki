This page describes how Firefox interacts with CAC on Outpost, what normal behavior looks like, and where confusion commonly arises.

The goal is to explain *why Firefox behaves the way it does*, not to provide browser-specific workarounds.

---

## Why Firefox (RPM)

Outpost supports CAC authentication in **Firefox installed as an RPM**.

This is a deliberate choice:

* The RPM build uses the system NSS database
* It integrates with system PKCS#11 providers
* It respects the system trust store

Flatpak browsers are sandboxed and do not have access to system PKCS#11 modules or the host trust store in a way that supports CAC.

---

## NSS and PKCS#11 in Firefox

Firefox uses **NSS (Network Security Services)** for cryptography and certificate handling.

For CAC authentication, NSS needs access to a PKCS#11 provider that exposes:

* Certificates stored on the CAC
* Private keys protected by the CAC

On Outpost, this access is provided indirectly through `p11-kit`.

---

## p11-kit and the "Missing CAC Module"

A common point of confusion is the absence of a module explicitly named "CAC" or "OpenSC" in Firefox.

Instead, Firefox typically shows a single module named:

* `p11-kit-proxy`

This is expected.

On Fedora-based systems:

* `p11-kit` aggregates available PKCS#11 providers
* Firefox loads the proxy module
* OpenSC is exposed *through* that proxy

The presence of `p11-kit-proxy` indicates that PKCS#11 integration is working.

---

## PIN Prompts and Certificate Selection

When accessing a CAC-enabled site:

* Firefox should prompt for a PIN
* You may be asked to select a certificate

Outpost configures Firefox to:

* Always ask which certificate to use
* Use the system trust store

This avoids silent or incorrect certificate selection.

If you are never prompted for a PIN, the problem is usually below the browser layer.

---

## Automatic Module Registration

Outpost includes a small user-level service that ensures Firefox can see PKCS#11 providers.

At login:

* Firefox's NSS database is initialized if needed
* PKCS#11 visibility is verified
* No manual module loading is normally required

This service is intentionally conservative and idempotent. It does not attempt to override Fedora defaults.

---

## Manual Module Loading (Usually Unnecessary)

In rare cases, Firefox may not see PKCS#11 providers automatically.

If manual loading is required:

* Open Firefox
* Navigate to `Settings → Privacy & Security → Certificates → Security Devices`
* Load the OpenSC module manually from:

```
/usr/lib64/pkcs11/opensc-pkcs11.so
```

If this is required consistently, it indicates a deeper integration issue and should be reported.

---

## Flatpak Browsers

Flatpak browsers are not supported for CAC authentication.

This is not specific to Outpost. The sandboxing model prevents reliable access to:

* System PKCS#11 providers
* Smart card devices
* Host trust configuration

If CAC authentication is required, use the RPM version of Firefox.

---

## Diagnosing Firefox-Specific Issues

When CAC works at the system level but not in Firefox:

* Verify PKCS#11 visibility:

```sh
nss-modules
```

* Confirm that `p11-kit-proxy` is present
* Start Firefox once to ensure NSS initialization

If problems persist, return to **CAC Diagnostics** and re-check lower layers.
