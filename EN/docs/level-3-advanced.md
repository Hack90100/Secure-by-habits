# Level 3 — Advanced: compartmentalization, isolation and threat modeling

Goal: survive targeted attention. This level assumes your adversary may be a
capable individual, an employer, a state actor, or all three — and that you
have accepted real daily friction in exchange.

## 1. Isolation as the core principle

Trust no single layer. Isolate by **compartment**:

- **Different identities** never meet: not the same OS user, not the same
  browser, not the same network route, not the same hardware if the stakes
  justify it.
- **Qubes OS** implements this at machine level with the Xen hypervisor:
  - Each activity gets its own qube (virtual machine): browsing, work,
    banking, notes, downloads.
  - Networking lives in dedicated network qubes; a compromised browser qube
    cannot silently watch other traffic.
  - Offline qubes have their netvm set to *none* — verified, not assumed.
  - USB devices are attached through a dedicated hardware qube; keyboard
    input to dom0 (the administrative domain) is blocked by policy.
  - Disposables open untrusted files (PDFs, images, links) and are destroyed
    after use.
- Practical pattern (illustrative names — use your own random ones):
  `sys-net` → `sys-firewall` → `sys-vpn-a` → work qubes;
  `sys-net` → `sys-whonix` (Tor gateway) → anonymous workstations;
  offline: `vm-notes-a`, `vm-ai-b`.
- **Whonix** (Tor gateway + workstation VMs) provides the Tor layer when you
  need anonymity *inside* a compartmentalized system.
- **Tails** covers the case where even persistence is unacceptable.

## 2. Hardware: TPM, secure boot, and physical reality
- **TPM (Trusted Platform Module):** a chip that anchors device identity and
  can attest (measure) the boot chain. Used for disk-key sealing — BitLocker
  keys are released only if boot components measure as expected.
- **Secure Boot / measured boot:** ensures firmware and bootloader have not
  been replaced silently. Enable both; on Linux pair them with LUKS full-disk
  encryption.
- **Physical threats beat software:** Evil-Maid attacks (modified boot
  firmware) and cold-boot attacks are the reason the answer is often "wrong
  laptop, wrong attack surface". Mitigations: encrypted swap, disabling
  sleep-to-RAM habits, verified-boot setups ( Heads, for specific hardware),
  and never leaving the device unattended in hostile zones.
- Assume border searches. Power devices fully off before crossing borders
  and travel with minimal data.

## 3. Supply chain: the modern silent attack
The software and hardware you install is only as trustworthy as its path to
you:

- Download checksums exist to prove **consistency**, not authenticity — and
  many projects publish neither. Verify through independent sources; distrust
  hashes published next to the download (any attacker who swaps the binary
  can swap the hash).
- Prefer reproducible-builds projects and signed releases.
- Firmware is code too: update router/laptop firmware deliberately; buy
  hardware from vendors with a track record, ideally with a sealed chain of
  custody you control (pay attention at purchase).
- Vendor updates after fresh releases deserve a short quarantine: wait before
  you update critical security qubes, watch for incident reports.

## 4. Email compartmentalization
Email is the identity spine of your life; segment it:

- One address for **government/administrative identity** (bank, taxes,
  doctor) — real name, never reused elsewhere.
- One for **work**.
- One (or aliases) for **commerce**.
- One or more for **pseudonymous identity** — created over Tor/VPN, tied to
  nothing real.
- Rule: an address registered with pseudonymous services is never used to
  reset a password on a real-name service, and vice versa.
- Self-hosting email is not necessarily more private (IP logs, deliverability
  problems); a trusted provider with good practices is usually the honest
  choice.

## 5. Tor, done properly
- Use **Tor Browser** — not Mullvad Browser, not "Tor over VPN shortcuts"
  unless you understand chain order (the last tunnel before the internet
  determines the IP the destination sees; VPN-after-Tor increases
  correlation risk per Whonix warnings).
- Keep the Tor identity sterile: no personal logins, default window size,
  no documents opened inside the anonymous compartment, close sessions when
  done.
- Verify your chain with check.torproject.org and a leak site; test that
  DNS answers do not come from your ISP.

## 6. Things worth exploring (often missed)
- **Verification instead of trust for everything:** even your own backups.
  Restore-test them, encrypted and offline.
- **Deniability options:** hidden volumes (VeraCrypt), decoy qubes — useful
  in narrow, specific threat models; dangerous if misused. Learn the law of
  your jurisdiction before relying on deniability.
- **Audio/visual OPSEC:** microphone and camera are network-independent
  risks; hardware disconnection or covers, and reviewing what smart devices
  hear.
- **Printers, routers, IoT:** every device is a listening post and a deanony
  mization vector; isolate them on their own network segment.
- **Meta-data hygiene:** photos carry GPS; documents carry authorship
  history; strips exist, use them before sharing.
- **Cash, persona separation, and consistency:** anonymity dies by
  correlation; the pseudonym that shops with your loyalty card is yours.
- **Room for improvement at every level:** even Level 1 users gain from
  alias emails; even Level 3 operators need someone else to review their
  setup. Isolated hardening has a failure mode all of its own: mistakes no
  one else can see.

## 7. The uncomfortable truths
- Perfect privacy does not exist. Compartmentalization reduces blast radius,
  it does not eliminate risk.
- Discipline decays. Automate what you can (DNS filtering, policies),
  simplify what you cannot.
- Security that is too annoying gets bypassed by you — the weakest link —
  within weeks. Build for the level you will sustain.
