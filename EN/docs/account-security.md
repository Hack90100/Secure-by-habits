# Account security: the tier ladder

## Authentication tiers (strongest practical order)

| Tier | Method | Protects against | Cost |
|---|---|---|---|
| 0 | Password only | Nothing meaningful | — |
| 1 | SMS 2FA | Weak attacker, password leaks | SIM-swap risk |
| 2 | TOTP app (Aegis, 2FAS, Raivo…) | Password leaks + SIM swap | Needs backup codes |
| 3 | Passkeys | Phishing + everything above | Needs ecosystem support |
| 4 | Hardware security keys (FIDO2/WebAuthn) | Phishing, remote theft, SIM swap | Buy 2 keys |

Rules for every tier:
- **Two** hardware keys registered (one carried, one in a drawer). Losing a
  single key without a backup locks you out.
- Store recovery codes offline (printed, in a safe place), never in your
  inbox.
- Order of importance: **primary email first** (it resets everything else),
  then banking, then password manager, then social.

## Passwords
- Long and unique beats complex and reused: a four-or-five-word passphrase or
  a 20-character generated string, different on every site.
- Managed in a password manager (Bitwarden, KeePassXC, 1Password). The
  master passphrase is the only one you memorize.
- Alphanumeric minimum everywhere you cannot use a manager (rare).
- Never store passwords in browsers synced to accounts you consider
  sensitive at higher levels.

## Social and professional accounts
- Professional: hardware key or passkey, aliases for registration, no
  personal-info recovery questions (answers are OSINT).
- Social: app-only TOTP minimum, review connected apps twice a year, hide
  follower lists and old posts, audit tagged photos — they are your OSINT
  surface as much as your own posts.
- Deactivate what you do not use. Dormant accounts are breach fodder.

## Recovery is security too
The strongest account dies to a weak recovery path: a phone number that got
recycled, a "mother's maiden name" answer posted publicly in 2014, a recovery
email that itself has no 2FA. Audit the recovery chain, not just the login.
