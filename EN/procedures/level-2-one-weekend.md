# Procedure 2 — Level 2: one weekend

**Time:** a weekend (6–10 hours spread over two days) + weekly maintenance.
**Prerequisite:** Procedure 1 completed.
**Hardware budget:** two hardware security keys (worth it — this is the
single biggest security upgrade in this guide).

## Saturday morning — Hardware keys (2h)

1. Buy **two** FIDO2/WebAuthn keys (e.g. YubiKey 5 series, Nitrokey). Two,
   not one: a lost single key means losing every account it protects.
2. Register both on your critical accounts, in order: email → bank →
   password manager → main professional accounts.
3. Keep TOTP enabled alongside the keys where services allow (fallback).
4. Print recovery codes. Physical drawer, not a screenshot.
5. Remove SMS 2FA from accounts that now have keys.
6. Test: sign out everywhere, then log back in with the key. Then log in
   using the *second* key. Both must work **before** you rely on them.

## Saturday afternoon — Browser and identity separation (2–3h)

1. Install **Mullvad Browser** (or harden Firefox: uBlock Origin, resist
   fingerprinting). This becomes your "research/shopping/anonymous-ish"
   browser.
2. Your everyday logged-in browser stays separate. Never log into personal
   accounts from the anonymous-side browser.
3. Set up **email aliases** (SimpleLogin, addy.io, or Apple's Hide My
   Email). From now on, every new registration gets a unique alias.
4. Migrate slowly: next time you touch an old account, switch its email to
   an alias. No big-bang migration needed.
5. Weekly ritual, calendar reminder: clear cookies in the anonymous browser.

## Sunday morning — VPN and data exposure (2h)

1. Choose an audited, no-logs VPN provider (Mullvad, Proton VPN, IVPN).
   Understand what you bought: your ISP no longer sees your destinations;
   the provider does. It is **not** anonymity — logins identify you.
2. Install it on devices where ISP-level profiling matters. Pay with the
   most anonymous method the provider accepts, if that matters to you.
3. Quarterly calendar reminder: search your own name and main usernames.
   Note what surfaces. This is your public attack surface.

## Sunday afternoon — Backups and maintenance (2–3h)

1. Apply **3-2-1**: three copies of important data, two different media,
   one offline/off-site.
2. Encrypt every backup: FileVault / BitLocker / LUKS full-disk, or
   VeraCrypt containers for archive drives.
3. **Restore-test one file** from the backup. An untested backup is a hope,
   not a backup.
4. Loyalty-card and app audit: delete apps you have not opened in three
   months; decline loyalty tracking where the discount is negligible.
5. Opt-out sweep (one hour, repetitive, worth it): major data-broker
   opt-out forms for your jurisdiction, "do not sell" flags, ad preference
   resets on the big platforms.

## Optional track — learn Linux without commitment

- Install Fedora or Debian in a virtual machine (VirtualBox/GNOME Boxes).
- Use it for a month for browsing and documents.
- Goal is literacy, not conversion: package managers, what runs at boot,
  what a telemetry-free system feels like. If it sticks, revisit Level 3.

## Verification

- [ ] Critical accounts authenticate with hardware keys (both keys tested)
- [ ] Email aliases exist for all registrations from today on
- [ ] VPN active on primary devices
- [ ] One backup restore-test completed successfully
- [ ] Broker/platform opt-outs submitted
- [ ] Calendar holds: weekly cookie-clear, quarterly self-OSINT

What you still do not have: protection against device seizure, targeted
network attacks, or compromised supply chains. Those are Level 3 topics.
