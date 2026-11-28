# Procedure 1 — Level 1: the first evening

**Time:** 60–90 minutes. **Hardware needed:** your current devices.
**Result:** tracking reduced, accounts meaningfully harder to take over.
Follow in order; do not skip the account steps for the settings steps.

## Step 1 — Password audit (20 min)

1. Open your email provider. Check **Settings → Security → recent activity /
   connected devices**. Sign out anything you do not recognize.
2. Check whether your main email password is reused anywhere. If it is,
   change the email password **now**, to a long passphrase (four or five
   unrelated words).
3. Install a password manager (Bitwarden or KeePassXC). Move your five most
   important accounts into it and let it generate new unique passwords for
   each. Do the rest over the coming week — one or two per day.

## Step 2 — Two-factor authentication (20 min)

Enable 2FA in this exact order (most critical first):

1. Primary email (this one unlocks everything else via password resets)
2. Bank / payment
3. Password manager account
4. Main social accounts

Use an authenticator app if offered; SMS if that's all there is. **Save the
recovery codes somewhere that is not your inbox** — print them or store them
in a drawer.

## Step 3 — Phone settings (20 min)

### iPhone/iPad
- Settings → Apple Account → Privacy: disable personalized advertising.
- Settings → Privacy & Security → Tracking: deny new apps by default.
- Settings → Privacy & Security → Analytics & Improvements: all OFF.
- Settings → Privacy & Security → Location Services: review per app; System
  Services → Significant Locations OFF.

### Android
- Settings → Privacy: disable ad personalization / reset advertising ID.
- Settings → Security → Google Play Protect on; review app permissions
  (Settings → Privacy → Permission manager) and revoke camera/location/
  microphone for anything that does not obviously need it.

## Step 4 — Computer settings (20 min)

### Windows
- Settings → Privacy & security → General: advertising ID OFF.
- Diagnostics & feedback: required minimum; tailored experiences OFF.
- Permission manager: same review as the phone.

### macOS
- System Settings → Privacy & Security → Analytics: all OFF.
- Safari → Prevent cross-site tracking ON, hide IP from trackers ON.

## Step 5 — Know the trade-offs before you hit them

- Some platforms delay sensitive account changes as anti-theft protection —
  Apple, for example, can impose a waiting period (roughly an hour,
  sometimes more) on security-setting changes. Do Step 6 calmly at home,
  not five minutes before you need the device.
- Disabling personalized ads does not mean fewer ads, only untargeted ones.
- Expect some app features (sync, autofill, "smart" suggestions) to degrade.

## Step 6 — Behavior rules (permanent, no settings involved)

- Updates install automatically, always.
- Unexpected message asking for payment or credentials = scam until proven
  otherwise, especially with urgency ("your account will be closed").
- Two email addresses minimum: one for banking and administration, one for
  shopping and newsletters.
- Before answering any "security question" online, remember: the truthful
  answer may already be public. Lie consistently (store the lie in your
  password manager's notes field).

## Verification

You are done when all of these are true:
- [ ] Email password is unique and 15+ characters
- [ ] Email, bank, and password manager all have 2FA
- [ ] Recovery codes exist offline
- [ ] Ad personalization disabled on phone and computer
- [ ] Location permissions reviewed on every device

Total: one evening. Stop here unless something in the
[threat model worksheet](../docs/threat-model-worksheet.md) pushed you past
Level 1.
