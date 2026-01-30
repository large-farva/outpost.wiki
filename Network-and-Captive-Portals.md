This page covers a common source of confusion: network access problems that look like CAC failures but are not.

In particular, captive portals on hotel, airport, and guest Wi-Fi networks can interfere with CAC-enabled browsing in ways that are easy to misdiagnose.

## What a Captive Portal Is

A captive portal is a network that blocks general internet access until you complete a login or accept terms of service.

Typical examples include:

* Hotels
* Airports
* Conference venues
* Guest or public Wi-Fi networks

Until the portal is satisfied, the network will:

* Intercept HTTP/HTTPS traffic
* Redirect requests to a login page
* Block or partially block TLS connections

## Firefox Behavior on Outpost

Outpost disables Firefox’s automatic captive portal detection.

This is intentional.

Automatic portal detection relies on background network requests and heuristics that are often undesirable in controlled or security-conscious environments.

The tradeoff is that Firefox will not automatically pop up a “Sign in to network” page.

## How This Affects CAC Browsing

When connected to a captive portal network:

* HTTPS requests may fail or be redirected
* TLS handshakes may not complete
* CAC-enabled sites may never prompt for a PIN

This can look like:

* CAC authentication is broken
* Firefox is not seeing the CAC
* Certificates are missing or invalid

In reality, the network is blocking access before CAC authentication can occur.

## Recognizing a Captive Portal Issue

Strong indicators that you are dealing with a captive portal:

* CAC works on other networks
* Reader and card are detected normally
* CAC diagnostics show no errors
* Websites fail to load without any CAC prompt

If all CAC layers are functioning but *no site loads correctly*, suspect the network first.

## Accessing the Portal Manually

On networks with captive portals, you may need to trigger the login page manually.

Common approaches:

* Visit a plain HTTP site (for example, `http://neverssl.com`)
* Open a known non-HTTPS address

Once the portal login is completed, normal browsing—including CAC-enabled sites—should work.

## Why This Is Not a CAC Problem

Captive portals operate below the application layer.

They interfere with:

* DNS resolution
* TCP connections
* TLS handshakes

CAC authentication happens *after* a successful TLS connection is established. If the network prevents TLS from completing, CAC will never be reached.

Restarting smart card services or reloading PKCS#11 modules will not help in this situation.

## When to Investigate Further

If:

* The portal login is completed
* Non-CAC HTTPS sites load normally
* CAC-enabled sites still fail

Then return to the CAC diagnostics pages and investigate the trust or middleware layers.