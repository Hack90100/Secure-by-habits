# Operating systems: architecture and recommendations

There is no single "most private" OS. Each architecture defends against a
different adversary. Pick by threat model, not by fashion.

## The four architectures

### 1. Monolithic consumer OS — Windows, macOS, stock Linux
Everything runs with broad permissions on one system. A browser exploit or a
malicious download can touch your files, your browser session, and your
keychain in one move.

- **Strengths:** usability, ecosystem, hardware support.
- **Weaknesses:** one compromise = everything compromised; heavy telemetry
  by default (both Microsoft and Apple collect data, described in their
  respective privacy policies and configurable to a degree).
- **Who it fits:** Level 1. With hardening (Level 1 guide), both are
  defensible for people whose adversary is "hackers, advertisers, mass
  surveillance", not "targeted attackers".

### 2. Hardened single-user Linux — Fedora, Debian, Arch with hardening
Same architecture as above, but: no commercial telemetry, full package
transparency, and you control every component.

- **Strengths:** transparency, no ad-driven data collection, better privacy
  defaults achievable.
- **Weaknesses:** you are responsible for hardening; hardware vendor support
  varies; user error is a real risk.
- **Who it fits:** Level 2 and above, or Level 1 users already comfortable
  with Linux.

### 3. Amnesic live system — Tails
Boots from USB, routes **everything** through Tor, and leaves **nothing** on
the machine after shutdown. Every session starts identical.

- **Strengths:** near-zero forensic footprint; forced Tor; same fingerprint
  as every other Tails user.
- **Weaknesses:** slow (Tor), unusable for daily work, documents you forget
  to save are gone forever, persistence volume is deliberate opt-in.
- **Who it fits:** people who need anonymity for *sessions* — sources,
  activists, anyone whose activities must not be linked to their identity.
  Not a daily-driver OS.

### 4. Compartmentalized hypervisor — Qubes OS
One machine, many isolated virtual machines (qubes). Your banking browser,
work documents, random downloads, and personal notes each live in a separate
qube. If one is compromised, the others are untouched. The network stack runs
in its own dedicated qube, offline qubes never get a netvm at all, and USB
devices are passed through a separate hardware qube — never straight into
trusted ones.

- **Strengths:** strongest single-machine architecture available on commodity
  hardware; security by *isolation*, not by trust.
- **Weaknesses:** steep learning curve, hardware compatibility limited to
  specific (typically larger) laptops, RAM-hungry, daily friction is real.
- **Who it fits:** Level 3, and anyone whose threat model includes targeted
  attacks.

## Recommendations by profile

| Profile | Recommendation |
|---|---|
| Wants their current laptop, minimum change | Keep Windows/macOS, follow Level 1 |
| Ready to learn, wants control | Fedora or Debian + Level 2 habits |
| Needs anonymity for sessions | Tails from USB (learn it before you need it) |
| Adversary is serious, accepts friction | Qubes OS, ideally with Whonix/Tor qubes |

A common and sensible combination at the top level: **one Qubes machine for
sensitive work, plus a separate cheap machine or live Tails USB for
anonymous activity.** Never mix identities on the same device or account.
