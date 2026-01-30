This page explains how certificate trust is handled on Outpost, where the DoD certificates come from, and how applications consume that trust.

Trust issues are often confused with CAC or reader problems. In practice, they are separate concerns and should be debugged separately.

## What "Trust" Means in This Context

When using a CAC, two independent things must work:

1. The system must be able to access the private keys and certificates on the card
2. The system must trust the certificate authorities (CAs) that issued those certificates

The first part is handled by the smart card stack (PC/SC, OpenSC, PKCS#11).

This page focuses on the second part: **certificate trust**.

## Source of DoD Certificates

Outpost vendors the official **DoD PKCS#7 certificate bundle** directly in the repository.

Key points:

* The ZIP file is downloaded **as-is** from the DoD Cyber Exchange
* The filename is unchanged from the official distribution
* No certificates are added, removed, or modified
* A SHA-256 checksum is included to verify integrity

This makes the trust source explicit, auditable, and reproducible.

## Where the Certificates Live

In the built system, the vendored bundle is located at:

```
/usr/share/outpost/certs/
```

During image build:

* PKCS#7 bundles are extracted
* Certificates are converted to PEM
* A combined PEM file is installed into the system trust anchors

The installed trust anchor lives at:

```
/etc/pki/ca-trust/source/anchors/dod-trust-bundle.pem
```

## Fedora System Trust Store

Fedora uses a centralized trust store managed by `p11-kit` and `ca-certificates`.

Important characteristics:

* Trust anchors are stored as PEM files
* `update-ca-trust` generates derived trust databases
* Applications do not read anchor files directly

After updating anchors, `update-ca-trust` must be run to regenerate the trust database. Outpost does this at build time.

## How Applications Use Trust

Most applications on Outpost rely on the system trust store:

* Firefox (RPM) via NSS
* OpenSSL-based tools
* Other TLS-enabled system software

Because trust is centralized:

* Installing DoD CAs once benefits all compliant applications
* Trust behavior is consistent across the system

## Diagnosing Trust Problems

Trust issues usually present as:

* Browser warnings about untrusted issuers
* TLS failures after successful CAC PIN entry
* Sites rejecting client certificates

These symptoms indicate:

* The CAC was accessed successfully
* The problem is *not* reader or middleware related

To inspect the trust store:

```sh
trust list | grep -i dod
```

You should see DoD certificate authorities listed.

## Common Misconceptions

### "My CAC works, but the site is not trusted"

This usually means:

* The card and PKCS#11 stack are working
* The issuing CA is not trusted by the system

Check the trust store before debugging the smart card stack.

---

### "Restarting pcscd fixed a trust error"

This is coincidence.

PC/SC services have no involvement in certificate trust. Restarting them does not change CA trust state.

## Updating the DoD Bundle

When the DoD publishes updated certificates:

1. Download the new PKCS#7 ZIP from the official source
2. Replace the existing ZIP in the repository
3. Regenerate the SHA-256 checksum
4. Commit both files together

No other processing should be performed.

The build process will handle extraction and installation.
