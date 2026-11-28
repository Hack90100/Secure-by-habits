# Level 2 — Careful: meaningful protection without full reinvention

Goal: you keep your OS and your life, but you adopt the habits and tools that
make you a hard target for credential theft, profiling, and data brokers.
One weekend of setup, then it is just maintenance.

## 1. Upgrade account security
- Move critical accounts (email, banking, password manager, primary social)
  from SMS/TOTP to **hardware security keys** (FIDO2/WebAuthn — e.g. YubiKey,
  Nitrokey). Register **two** keys: one on your keyring, one stored safely
  at home. A stolen laptop no longer gets anyone into your accounts.
- Switch to **passkeys** where services offer them.
- Read [account-security](account-security.md) for the full tier
  ladder.

## 2. Browser discipline
- Use a browser that does not bleed identity: **Mullvad Browser** (designed
  to look like every other user) or Firefox with hardening (resist
  fingerprinting, first-party isolation, uBlock Origin).
- Keep one browser for logged-in personal accounts and **never mix** it with
  anonymous browsing. Cookies and logins link sessions; a "private window"
  on the same browser does not hide your IP.
- Consider email aliases (SimpleLogin, addy.io, or Apple Hide My Email) so
  every service has a different address — a breach at one company cannot be
  correlated with another.

## 3. VPN — what it actually does
- A VPN moves trust from your ISP to the VPN provider: your ISP sees
  encrypted traffic to the provider; the provider sees your destinations.
- Useful against ISP profiling, local network snooping, and geographic
  restrictions. **Not** anonymity: logged-in accounts identify you regardless
  of IP.
- Choose an audited, no-logs provider in a decent jurisdiction (Mullvad,
  Proton VPN, IVPN). Pay anonymously if that matters to you (cash/Monero
  where accepted).
- Know the limits: it does not hide activity from the sites you log into.

## 4. Learn to read what an app or website collects
This is the single highest-leverage skill at this level:

- Check permission requests: why would a flashlight need contacts?
- Skim the data-safety / privacy nutrition labels of the apps you install.
- Prefer apps that function offline; grant permissions temporarily where the
  OS allows it.

## 5. Maintenance habits
- **Clear cookies/cache regularly** (weekly is fine) — or better, use
  container tabs / separate browser profiles so clearing is rarely needed.
- **Backups — the 3-2-1 rule:** three copies, two different media, one
  offline or off-site. Ransomware and lost laptops end more privacy projects
  than hackers do. Encrypt the backups (FileVault, BitLocker, LUKS, or
  VeraCrypt containers).
- Review app installs monthly; delete what you stopped using.
- Google yourself once a quarter: what is findable, and can you request
  removal?

## 6. Data broker and scraping awareness
- Huge companies build dossiers from apps, loyalty cards, public records and
  purchase data — for marketing, and those dossiers leak to whoever buys
  them.
- Opt-out where possible: data broker opt-outs, DMA opt-outs, "do not sell"
  flags, email aliasing, and refusing loyalty-card tracking are all real
  reductions.
- Understand that anything public (profiles, comments, photos) is scraped by
  default. Assume your old forum posts are attached to your name forever.

## 7. Dabble with Linux (optional, valuable)
Install Fedora or Debian in a virtual machine or on an old laptop just to
learn. At this level it is about literacy: understanding what a package
manager is, what actually runs on your machine, and what telemetry-free looks
like. If it sticks, it becomes your daily OS; if not, you still learned how
systems work.

## What Level 2 does NOT protect against
Device seizure and forensics, supply-chain compromise, and network-level
adversaries with physical access. For that, see Level 3.
