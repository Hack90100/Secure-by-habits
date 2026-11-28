# Password managers: local, not cloud — and why

**Our recommendation: KeePassXC. Local. Free. No account, no cloud.**

## Why not the cloud?

A cloud password manager puts all your passwords on a company's servers.
Yes, they are encrypted. But that company becomes a target: one
successful attack against their servers, one bug, one insider, one
legal order — and the entire vault of millions of users is in the hands
of attackers or authorities. It has happened to big password companies
and to countless other "secure" services before them.

The logic is the same as the data-broker section of the simple guide:
**data that is stored somewhere can be stolen from somewhere.** A local
vault means the only copy is on your machine. Nothing to hack remotely,
because there is nothing online to attack.

Trade-off to know honestly: with a cloud manager, losing your phone
means your passwords are still in the cloud. With a local vault, YOU are
responsible for backups. This guide covers that.

## Why KeePassXC

- Free and open source — thousands of eyes can inspect the code.
- Saves everything in **one encrypted file** (the "vault"). That file is
  a normal file: you can copy it to a USB stick, an encrypted drive, a
  backup disk.
- Works on Windows, macOS, Linux; companion apps exist for phones
  (KeePassDX on Android, Strongbox/KeePassium on iOS).
- No internet connection needed, ever.

## Getting started (10 minutes)

1. Download KeePassXC **only from the official site** (keepassxc.org).
   Check the download's fingerprint if you can — same habit as for any
   software.
2. Create a new database. This file is your vault, e.g.
   `my-passwords.kdbx`.
3. Set the master passphrase — see the level guide below.
4. Start adding your accounts: let the built-in generator create long
   random passwords. Change your most important accounts first: email,
   bank, computer login.

## Making backups (the duty that comes with "local")

Without the cloud, the vault lives where you put it. So:

- Copy the vault file to a USB stick every month. Two copies minimum.
- Keep one copy outside your home (office drawer, family member) if you
  can.
- If the computer dies AND all copies are gone, the passwords are gone.
  No support hotline can recover them. That is the price and the point.

## The master passphrase — the harder it is to guess, the safer the vault

The vault file is encrypted. Someone who steals the file must guess
your master passphrase to open it. Your passphrase is the only lock.
Three levels:

**Level 1 — simple and effective (everyone):**
Four or five unrelated common words: `river-cactus-telescope-lantern-89`.
Long beats complicated: this is far stronger than `P@ssw0rd!2026` and
far easier to remember. Technique: pick words from a book at random, or
let the dice decide (search "diceware").

**Level 2 — harder discovery (careful people):**
Six or seven words, and strengthen the vault's slow-hash settings:
in KeePassXC, Database → Database Security → increase "memory usage"
and "iterations" (e.g. 128 MiB, 10 iterations). This makes every
guessing attempt slower — a stolen file takes years longer to brute-force.
Never type the passphrase on a borrowed computer. Write a hint, not the
passphrase, and store it away from the vault.

**Level 3 — highest (professional / paranoid):**
Diceware of 7+ words; the vault file stored on an encrypted volume
(VeraCrypt/LUKS) or an encrypted USB stick, itself kept offline; the
database unlocked with **challenge-response via a YubiKey** (KeePassXC
supports it natively) so the file cannot even be opened without the
physical key; and the passphrase known by no written record anywhere.
See the YubiKey guide for that setup.

## What a password manager cannot fix

- A keylogger on your computer records your master passphrase as you
  type it. Malware beats encryption — keep the system clean.
- Someone watching over your shoulder. Type it privately.
- Forgetting it. There is no reset. Which is why backups of the *vault
  file* exist — but never a written copy of the *passphrase*.
