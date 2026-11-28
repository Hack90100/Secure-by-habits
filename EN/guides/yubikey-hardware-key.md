# Hardware keys (YubiKey, Nitrokey) — for professional and high-risk people

This guide is for you if your accounts protect professional data, money,
sources, or a public position — in short, if a stranger getting into your
accounts would be more than an inconvenience. Everyone else can use the
cheaper tiers (app codes) and add a key later.

## What it is, in one sentence

A **hardware security key** is a small physical device that performs
your logins itself: a website can only accept it if the address in your
browser is the genuine website. No key, no login — no matter how good
the thief's password is.

## Why it beats everything else

**Phishing example.** A near-perfect fake page of your email provider.
You type your password — it lands on the criminal's server. With app
codes, they ask you for the next code too and log in right away. With a
hardware key, the login **fails automatically**: the key sees the
address is wrong and refuses to speak. You made a human mistake; the
hardware corrected it.

**Stolen database example.** Criminals hold your password from a
website breach and try it on your email. The site demands the physical
key. They are on another continent. Blocked.

**Malware example.** A infected computer can steal passwords you type —
it cannot steal the cryptographic secret inside the key, because it
never leaves the device.

## Setup procedure

1. **Buy two** keys from the manufacturer directly (YubiKey Security
   Series or Nitrokey; roughly 50–60 each). Two, always: a single lost
   key locks you out of every account it guards.
2. Register **both keys on your email account first** — email is the
   recovery path for everything else. Then: bank, password manager
   account (see the password manager guide), professional accounts.
3. Keep a second method enabled as fallback (app codes) if the service
   allows it, and print the recovery codes. Paper, drawer.
4. **Test before relying on it:** sign out everywhere, log in with key
   one, then with key two. Both must work.
5. Remove SMS 2FA from accounts that now have a key. SMS is the weakest
   factor; keeping it means keeping the weakest door open.
6. Store the spare key away from home, or in a sealed envelope somewhere
   you control. Never label it with the account names it protects.

## Level 2 vs Level 3 use

**Level 2 (careful):** two keys, registered on critical accounts, as
described above. Done in one evening.

**Level 3 (professional / paranoid):** additionally —
- Use the key's **challenge-response mode with KeePassXC** so your local
  password vault itself cannot be opened without the physical key.
- Keep one key used **only** for the highest-value accounts and never
  carried daily; if the daily key is lost or seized, the core accounts
  stay sealed.
- Consider the key's NFC form for mobile use, and a fake PIN behavior:
  after several wrong PIN attempts the key requires a reset — a thief
  gets a brick, not your logins.
- Where services support it, prefer **resident credentials / passkeys**
  stored on the key over simpler second-factor modes: fewer traces on
  the computers you use.
- Check the manufacturer's guidance on which firmware/model you buy;
  some older models had known vulnerabilities — buy current stock from
  the official store only (supply-chain habit from the Level 3 guide).

## Limits to know

- Lose both keys and use up the printed codes → account recovery is
  slow and painful. The two-keys-one-drawer rule exists for this.
- Not every service supports hardware keys yet. App-code 2FA remains
  the fallback tier.
- A key does not protect a session you have already opened on a
  compromised computer. It protects the login, not the infected machine.
