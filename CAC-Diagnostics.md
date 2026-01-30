This page is a practical companion to the **CAC Overview**. It focuses on diagnosing CAC problems by mapping symptoms to the layer of the stack that is likely at fault.

The key idea is simple: **do not debug everything at once**. Identify the failing layer, verify it works, then move upward.

---

## Quick Triage

If something is not working, start here:

```sh
cac-check
```

This command performs a basic readiness check and catches the most common configuration problems. It does not test hardware or network connectivity.

If `cac-check` reports failures, address those first.

---

## Layer-by-Layer Diagnostics

### 1. USB / Hardware Layer

**Symptoms**

* Reader LED does not light up
* Nothing changes when inserting or removing a CAC
* Reader works on another machine but not here

**What to check**

```sh
lsusb
```

You should see your smart card reader listed. If it does not appear:

* Try a different USB port
* Avoid hubs and docks if possible
* Check BIOS or firmware USB settings
* Verify USB passthrough if running in a VM

If the reader is not visible to the kernel, nothing above this layer will work.

---

### 2. PC/SC (pcsc-lite)

**Symptoms**

* Reader appears in `lsusb`, but CAC tools see nothing
* Insertion/removal events are not detected

**What to check**

```sh
scan
```

This runs `pcsc_scan` and watches for reader and card events.

Expected behavior:

* Reader is listed
* Inserting or removing a CAC produces output

Notes:

* `pcscd` is socket-activated and may start and stop automatically
* A stopped `pcscd.service` does not indicate failure

---

### 3. OpenSC

**Symptoms**

* Reader is detected by PC/SC
* CAC insertion is seen
* No certificates are visible to applications

**What to check**

```sh
reader-list
```

This lists readers as seen by OpenSC.

If no readers are listed:

* The reader may not be CCID-compatible
* Vendor-specific readers are not supported

If readers are listed but cards are not usable, the issue may be card-specific or related to PIN handling.

---

### 4. PKCS#11 and NSS (Firefox)

**Symptoms**

* Reader and card are detected
* Firefox does not prompt for a PIN
* CAC certificates do not appear in Firefox

**What to check**

```sh
nss-modules
```

You should see `p11-kit-proxy` listed.

Notes:

* Seeing `p11-kit-proxy` instead of a module named "CAC" is normal
* OpenSC is exposed through the proxy

If no PKCS#11 modules are listed at all:

* Firefox may not have initialized its NSS database yet
* Start Firefox once and retry

---

### 5. Trust Store

**Symptoms**

* CAC PIN prompt appears
* Authentication fails with certificate or trust errors
* DoD sites report untrusted issuer

**What to check**

```sh
trust list | grep -i dod
```

DoD certificate authorities should appear in the output.

If they do not:

* The trust bundle may not be installed correctly
* The system trust database may not be up to date

Trust issues are independent of reader or card detection.

---

## Common Pitfalls

### PC/SC looks idle or inactive

This is normal. `pcscd` exits when idle and is activated on demand. Do not treat this as an error.

---

### Firefox shows no CAC module

Firefox typically shows `p11-kit-proxy` instead of individual PKCS#11 modules. This does not indicate a problem.

---

### Flatpak browsers do not work

Flatpak browsers are sandboxed and do not have access to system PKCS#11 modules. This is expected behavior and not a misconfiguration.

---

## Diagnostic Philosophy

When troubleshooting:

* Start at the lowest layer
* Verify one layer at a time
* Ignore higher layers until lower ones work

Most CAC issues are simple once the failing layer is identified.
