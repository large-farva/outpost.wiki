This page explains how Common Access Card (CAC) support works on Outpost. It focuses on the actual components involved, how they fit together, and where problems usually arise.

The intent is not to provide step-by-step instructions, but to give you a mental model that makes troubleshooting straightforward.

---

## The Smart Card Stack (From the Bottom Up)

CAC support on a Linux desktop is not a single feature; it is a stack of cooperating components. When CAC authentication works, each of these layers is doing its job.

### 1. USB Reader and Kernel

At the lowest level, the smart card reader is just a USB device.

* The kernel must detect the reader
* The device must be visible via USB enumeration
* No user-space CAC tooling is involved at this stage

If the reader does not appear at this level, nothing above it will work.

---

### 2. PC/SC (pcsc-lite)

PC/SC is the standard user-space interface for smart cards on Linux.

On Outpost:

* `pcscd` is socket-activated
* The daemon starts automatically when a client requests access
* CCID-compatible readers are handled by `pcsc-lite-ccid`

This layer is responsible for detecting card insertion/removal events and exposing readers to applications.

---

### 3. OpenSC

OpenSC provides the actual CAC/PIV implementation.

Its responsibilities include:

* Understanding CAC/PIV card layouts
* Handling PIN verification
* Exposing keys and certificates via PKCS#11

OpenSC does **not** talk directly to USB devices. It relies entirely on PC/SC to communicate with the reader.

---

### 4. PKCS#11

PKCS#11 is the standard interface applications use to interact with smart cards and other cryptographic tokens.

OpenSC exposes a PKCS#11 module (`opensc-pkcs11.so`) which applications can load to access CAC certificates and keys.

Applications generally do not talk to OpenSC directly; they talk to PKCS#11.

---

### 5. p11-kit

`p11-kit` acts as a broker for PKCS#11 modules.

Instead of every application loading individual PKCS#11 libraries, `p11-kit`:

* Discovers PKCS#11 modules system-wide
* Exposes them through a single proxy module
* Handles trust and policy integration

On Fedora-based systems, this proxy is typically named **p11-kit-proxy**.

This is expected behavior.

---

### 6. NSS and Applications (Firefox)

Firefox uses NSS (Network Security Services) for cryptography and certificate handling.

In modern Fedora setups:

* Firefox loads the `p11-kit-proxy` module
* `p11-kit` exposes OpenSC through that proxy
* CAC certificates appear and function normally

Because of this, you may **not** see a module named "CAC Module" in Firefox. Instead, you will see `p11-kit-proxy`.

This does not indicate a problem.

---

## Trust and Certificates

CAC authentication usually involves two distinct things:

1. Accessing private keys on the CAC
2. Trusting the certificate authorities that issued those certificates

Outpost handles trust separately from the smart card stack itself.

* DoD CA certificates are installed into the system trust store at build time
* Applications that respect the system trust store (including Firefox) inherit that trust

If CAC authentication fails with certificate or trust errors, the issue is usually in the trust layer, not the card reader.

---

## Common Points of Confusion

### "Firefox does not show a CAC module"

On Fedora, Firefox typically shows `p11-kit-proxy` instead of individual PKCS#11 modules. This is normal and expected.

As long as CAC certificates are visible and PIN prompts appear when accessing CAC-enabled sites, the setup is working.

---

### "pcscd.service keeps stopping"

This is also expected.

`pcscd` is socket-activated and exits when idle. The presence or absence of a running `pcscd.service` is not a reliable indicator of CAC functionality.

---

### "The reader works on another system but not here"

Most issues fall into one of these categories:

* USB device not detected by the kernel
* Reader not CCID-compatible
* VM or docking station USB passthrough problems
* Missing or unsupported vendor-specific readers

Outpost intentionally supports CCID-compatible readers via standard drivers.

---

## How to Use This Information

When diagnosing CAC issues:

1. Identify which layer is failing
2. Ignore layers above it until the lower one works
3. Use the diagnostic tools appropriate to that layer

The **CAC Diagnostics** page builds directly on this model and maps common failures to specific checks.

---

## Related Pages

* CAC Diagnostics
* Firefox and CAC
* Trust Store and Certificates
* Network and Captive Portals
