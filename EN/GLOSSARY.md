# Glossary

Plain-language definitions. Every term used in this guide is explained here
so no document has to stop and define things mid-sentence.

**2FA (two-factor authentication)** — logging in with something *and*
something else: password plus a code, key, or passkey.

**TOTP** — the rotating 6-digit codes from an authenticator app (Aegis,
2FAS, Google Authenticator). Lives on your device; phishable but far better
than SMS.

**Passkey** — a login credential stored by your device or password manager,
bound to a specific website. Cannot be typed into a fake site.

**Hardware security key** — a physical USB/NFC key (YubiKey, Nitrokey) that
performs the login handshake itself. Immune to phishing; a stolen website
database does not contain it.

**SIM swap** — an attacker transfers your phone number to their SIM,
capturing SMS codes. The reason SMS 2FA ranks low.

**Threat model** — a plain statement of what you protect, against whom, and
what you accept losing. The starting point of all three levels.

**OSINT (Open-Source Intelligence)** — gathering information about someone
from public sources: search engines, archives, breach dumps, photo metadata.

**OPSEC (Operational Security)** — the habits that keep your activities from
being correlated: separating identities, minimizing traces, consistent
behavior.

**Metadata** — data *about* data: photo GPS coordinates, email headers,
document authorship. Often reveals more than the content.

**Data broker** — a company that aggregates and sells profiles compiled from
apps, loyalty programs, public records, and purchase history.

**E2EE (end-to-end encryption)** — only you and the recipient hold the keys;
the provider cannot read the content. Note: metadata (who, when, how often)
may still be visible to the provider.

**Zero-knowledge provider** — a service architecturally unable to read user
data even under legal pressure, because it never holds the keys.

**Fingerprinting (browser)** — identifying you by your browser's unique
combination of fonts, screen size, settings — even with no cookies.

**Supply-chain attack** — compromising software (or hardware) *before* it
reaches you, e.g. a poisoned update, so trusting the source is not enough.

**LUKS / BitLocker / FileVault** — full-disk encryption for Linux / Windows /
macOS respectively. Makes a powered-off device unreadable without the key.

**TPM (Trusted Platform Module)** — a chip that anchors device identity and
measures the boot process; used to seal disk-encryption keys.

**Evil-maid attack** — physical tampering with a device (usually its boot
firmware) while unattended.

**Hypervisor** — the software layer that runs isolated virtual machines
(Qubes OS uses Xen). Compromise of one guest does not equal compromise of
the others.

**Qube** — a virtual machine in Qubes OS. `sys-*` qubes provide services
(network, USB), `dvm-*` are disposable templates, others are workspaces.

**Disposable qube** — a throwaway qube created for one task (opening an
untrusted PDF) and destroyed afterwards.

**Netvm** — the network provider of a qube. An empty netvm means the qube
has no network path at all.
