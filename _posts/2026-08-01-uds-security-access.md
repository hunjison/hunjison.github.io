---
title: "UDS Security Access: How the Seed-and-Key Handshake Fails"
date: 2026-08-01 14:00:00 +0900
categories: [Automotive Security]
tags: [uds, can, iso-14229, reverse-engineering]
media_subpath: /assets/img/posts/2026-08-01-uds-security-access
mermaid: true
published: false # hidden from the site; delete this line to publish
---

Unified Diagnostic Services (UDS, ISO 14229) gates privileged operations —
flashing firmware, writing calibration, clearing immobilizer state — behind
service `0x27`, **Security Access**. The design is a challenge-response
handshake. The weakness is almost never the handshake itself.

## The handshake

The tester requests a seed, the ECU returns a random value, and the tester must
return a key derived from it. Only the correct key unlocks the session.

```mermaid
sequenceDiagram
    participant T as Tester
    participant E as ECU
    T->>E: 27 01 (requestSeed)
    E-->>T: 67 01 <4-byte seed>
    Note over T: key = f(seed)
    T->>E: 27 02 <4-byte key>
    E-->>T: 67 02 (positive response)
    Note over T,E: session unlocked
```

## Where it actually breaks

The security of `0x27` rests entirely on `f()` — the key derivation — staying
secret. In practice it frequently does not:

| Weakness | Why it happens |
|---|---|
| `f()` is a fixed algorithm in the tester binary | Recoverable by reverse engineering an OEM diagnostic tool |
| Seed is not random | Some ECUs return a counter, or a constant after reset |
| No attempt limiting | Brute force against a 16-bit key becomes practical |
| Same `f()` across a whole vehicle line | One recovery compromises every ECU in the family |

> Seed entropy is worth checking first. Request a seed, reset the ECU, request
> again. If the value repeats, the handshake is replayable and no key recovery
> is needed at all.
{: .prompt-tip }

## Reading it off the bus

The exchange is plain on CAN. With `can-utils` against a SocketCAN interface:

```bash
# ISO-TP request/response on the usual diagnostic pair
isotpsend -s 7E0 -d 7E8 can0 <<< "27 01"
isotprecv -s 7E8 -d 7E0 can0
```

A captured frame pair looks like this:

![UDS 0x27 exchange captured in candump](uds-seed-key-capture.png)_Seed request and response on `can0`, addressed to ECU `0x7E0`_

> Never run this against a vehicle you do not own or are not authorized to test.
> Unlocking a programming session on a live car can leave an ECU in a
> non-bootable state, and on a moving vehicle it is genuinely dangerous.
{: .prompt-danger }

## What good looks like

ISO/SAE 21434 pushes toward treating key derivation as a managed secret rather
than an obfuscated constant[^1]. Concretely: per-ECU keys provisioned at
manufacture, an HSM holding the derivation, real attempt limiting with
exponential backoff, and seeds from a hardware RNG.

The gap between that and a fixed algorithm compiled into a tester binary is the
entire attack surface.

[^1]: ISO/SAE 21434:2021, *Road vehicles — Cybersecurity engineering*, clause 10.
