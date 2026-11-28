# Procedure 4 — Locking down one account (30 minutes each)

Run this for every account that matters. One account per sitting, so
nothing gets skipped. Works at every level; hardware-key steps only apply
if you have them (else substitute app-based codes).

## The 12 steps

1. **Sign out all sessions** — Settings → Security → "log out other
   devices / sessions". Note any session you cannot explain.
2. **Change the password** — unique, manager-generated, 16+ characters.
3. **Audit recovery methods** — phone numbers and secondary emails. Remove
   every dead number and old address. A stale phone number is a door.
4. **Audit connected apps/permissions** — revoke everything you do not
   recognize or no longer use. Repeat every six months.
5. **Upgrade 2FA** — app codes over SMS; hardware key or passkey if
   available. Register two keys where supported.
6. **Save recovery codes offline** — printed, drawer. Never in this
   account's inbox, never in the same account's cloud notes.
7. **Review account information** — profile fields, birth date, phone
   visibility. Anything visible feeds OSINT; minimize or falsify.
8. **Check forwarding rules and filters** — a classic silent takeover
   residue: attackers add mail forwarding. Delete unknown rules.
9. **Check payment methods** — remove stored cards you do not actively use.
10. **Test the login** — sign out, sign back in fresh, confirm 2FA works.
11. **Set a review reminder** — twelve months out, to redo steps 1–10.
12. **Log the date** — in your offline notes: account, date, 2FA tier.
    Nothing else about the account belongs in writing.

## Red flags — situations that mean "lock this account TODAY"

A red flag is a warning sign that someone may already be trying to get
into this account, or will be able to soon. When you see one, do not put
the lockdown on a to-do list: sit down and run the 12 steps immediately.
Here is what each one actually looks like in real life:

### 1. A breach notification email mentioning this service

**What it looks like:** "We recently became aware that user data was
compromised" — from the service itself, or from a service like
HaveIBeenPwned telling you the site leaked your data.

**Why it's urgent:** when a site is breached, the attacker database
contains your email and possibly your password (even an old one) and
security answers. Criminals buy these lists and replay your password on
every other site you use.

**What it means concretely:** if the leaked password was reused anywhere,
assume that account is already owned. Change this account's password now,
then check everywhere else you reused it.

### 2. A login alert from a place you have never been

**What it looks like:** "New sign-in from Chrome on Windows — Buenos
Aires, Argentina" while you live in Zurich and use a Mac. Or a session
named "iPhone 14" when you have never owned an iPhone.

**Why it's urgent:** the attacker is *already inside*. Login alerts fire
after a successful intrusion, not before.

**What it means concretely:** run steps 1–5 in that order — sign out all
sessions, change the password, remove the recovery doors they may have
added, revoke apps they may have authorized, re-secure 2FA. An attacker
inside an email account adds a forwarding rule to receive your future
mail (step 8) and registers their own phone as a recovery number (step 3).
Kick them out from the bottom up.

### 3. A password you know is reused elsewhere

**What it looks like:** you just noticed that your streaming-site password
is the same one as your email password. Maybe you made a leak list from a
breach notification and saw the same password twice.

**Why it's urgent:** attackers do not hack sites one by one — they take
one leaked password and try it everywhere (called "credential stuffing").
Reuse means one leak unlocks several doors with one key.

**What it means concretely:** the *most important* account of the pair
goes first — if email and Netflix share a password, change email today,
Netflix tomorrow. Email is the master key: whoever controls it can reset
every other password you own.

### 4. The account can reset other accounts' passwords

**What it looks like:** any account whose registered email or recovery
address is another of your accounts. In practice: your email account, or
an old address that still forwards to your main inbox.

**Why it's urgent:** these accounts are not accounts, they are *keys*.
Compromising your email gives the attacker a "reset password" button for
your bank, your social media, your cloud storage — everything. Most
account takeovers never crack the target directly; they walk in through
the email that recovers it.

**What it means concretely:** if you even suspect compromise of such an
account, treat every account it can recover as compromised too: run this
procedure on the reset-chain account first, then on each account it can
recover.

### Two bonus triggers worth treating the same way

- **You lost a device that was still logged in** (phone stolen, laptop
  sold or lent without signing out) — sessions live on the device, so
  step 1 is not optional.
- **A provider announces a security incident** even before confirming
  scope — locking the account costs you 30 minutes; betting on their
  announcement being complete costs more.

### Why "today" and not "this weekend"

Attacks run on automation, not office hours. Between a breach dump being
sold and thousands of bots replaying it, the gap is measured in hours to
days. The 12 steps take half an hour; the damage from waiting a week can
be years of identity cleanup. When a red flag fires, the calendar loses.
