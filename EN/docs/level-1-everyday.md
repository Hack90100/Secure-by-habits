# Level 1 — Everyday: minimum effort, maximum honest benefit

Goal: an average person spends **one evening** doing this and is protected
against the majority of real-world harms: advertising tracking, account
takeover, casual snooping, and low-effort scams. No Linux, no jargon, no
extra purchases beyond maybe a password manager subscription.

## 1. Turn off what phones home (keep your current OS)

### Windows
- Settings → Privacy & security → General: disable the advertising ID and
  tailored experiences.
- Settings → Privacy & security → Diagnostics & feedback: set diagnostics to
  the required minimum, turn off "tailored experiences".
- Settings → Privacy & security → App permissions (location, camera,
  microphone, notifications): revoke for every app that doesn't need it.
- Settings → Accounts → sign in with a **local account or a minimal
  Microsoft account**, decline sync of activity history.
- Uninstall preinstalled adware ("suggested apps", third-party trials).

### macOS / iPhone / iPad
- Apple Account → Privacy: disable personalized advertising; limit ad
  tracking (App Tracking Transparency → ask apps not to track).
- Settings → Privacy & Security → Analytics & Improvements: turn **off**
  "Share analytics", "Improve Siri", iCloud Analytics.
- Location Services: per-app review; set System Services → Significant
  Locations off.
- Safari: "Prevent cross-site tracking" ON, "Hide IP address from trackers"
  ON.

### Be aware of the trade-offs
Hardening consumer OSes costs convenience, and companies price that in:

- **Apple example:** changing trusted devices, security questions or other
  account-security settings can trigger a waiting period (up to about an
  hour, sometimes longer) as an anti-theft measure. If you plan to tighten
  your account, do it at a calm moment — not at the airport checkout.
- Turning off personalized ads does **not** mean fewer ads — only ads that
  are not tailored.
- Some app features degrade politely-but-noticably (auto-fill, sync,
  "smart" suggestions).

None of these are reasons to skip the settings. They are just the price tag.

## 2. One strong password habit
- Every password **alphanumeric, long and unique**: think a memorable phrase,
  not `Password123` and not one password reused anywhere.
- If remembering dozens of passwords is impossible, use a **password
  manager** (Bitwarden, KeePassXC, or the built-in ones). One master
  passphrase in your head, everything else generated.
- Never reuse the passwords of your primary email anywhere else. Your email
  account is the master key to everything else via password resets.

## 3. Two-factor authentication — the minimum that is actually fine
- Enable 2FA **everywhere important first**: email, bank, social accounts.
- For an average person, **SMS or authenticator app (TOTP)** is already a
  massive upgrade over nothing. App over SMS if offered — SIM-swap attacks
  target SMS codes.
- See [account-security](account-security.md) when you are ready
  to go further (hardware keys are a Level 2 upgrade, not required here).

## 4. Jurisdiction awareness (keep this simple)
If you are not a resident of the country where a company is headquartered,
understand the practical consequences:

- A company incorporated in the United States (Apple, Microsoft, Google…) can
  be compelled by US legal process to hand over data. Non-US residents have
  fewer procedural protections when the data sits on US soil.
- Large states can access data held by large national champions far more
  easily than data held by a small foreign provider that must fight the
  request in another jurisdiction.
- Practical Level 1 conclusion, without paranoia: **prefer providers
  headquartered in your own region when the provider is trustworthy, and be
  conscious that free services from giant corporations are paid for with
  data.** You do not need to abandon Apple tomorrow; you need to know what
  you are exposed to.

## 5. Behavior that costs nothing
- Updates on, always. Most real-world compromises exploit patched holes.
- Think before clicking: unexpected payment demand + urgency = scam until
  proven otherwise.
- Different accounts for different purposes: a "clean" email for banking,
  a separate one for newsletters and shopping.

## What Level 1 does NOT protect against
Targeted attacks, forensic examination of a seized device, and everything in
the scenarios document marked "needs Level 2/3". Be honest about that and
move up if your situation requires it.
