# Real-world scenarios: where each level saves you

Honest scenarios, mapped to what each protection level actually does.

## Scenario 1 — The reused password
*A forum you used in 2019 is breached. You reused that password on your email.
Attackers log into your email, reset your bank password, drain the account.*
- **Level 1:** unique passwords + 2FA stops it at the reset step. ✔
- Without it: nothing stops it. ✖

## Scenario 2 — The convincing text message
*"Your parcel is waiting — pay €1.80 customs fee." You tap the link, the page
looks official, you enter card details.* Card data stolen. Later, 2FA codes
are phished in real time.
- **Level 1:** behavior rule (unexpected payment + urgency = scam) catches it.
- **Level 2:** hardware keys physically cannot be phished — the origin check
  fails. ✔✔

## Scenario 3 — The recycled phone number
You changed mobile carriers years ago. Your old number was reassigned. The
bank's recovery still lists it.
- **Tier-1 SMS 2FA:** now an attack surface, not a defense. ✖
- **Level 2 recovery hygiene:** audit removes dead numbers; hardware keys
  make the number irrelevant. ✔

## Scenario 4 — The sold dossier
Your grocery loyalty card, fitness app and free streaming trials quietly
built a marketing dossier. It is sold; the buyer's database is breached;
your habits, address and health-adjacent data leak together.
- **Level 1:** partial (limits app-level tracking).
- **Level 2:** aliases, refusals, and opt-outs shrink the dossier. ✔

## Scenario 5 — The hostile ex or stalker
Someone who once had your phone wants to know where you are and who you talk
to. Stalkerware, account access, cloud-photo snooping.
- **Level 1:** change passwords everywhere, 2FA, check account recovery and
  connected devices — this genuinely ends most cases. ✔
- **Level 3:** separate devices/identities keep location and contacts
  unlinkable even if one identity is compromised. ✔✔

## Scenario 6 — The malicious USB stick
A USB drive "lost" in the parking lot. Plugged in, it types keystrokes as a
keyboard (BadUSB) and launches something.
- **Do not plug in found hardware.** Ever.
- If your work requires testing unknown hardware: only inside an isolated
  VM/hardware qube, with keyboard input to the administrative domain blocked
  by policy. **Level 3 territory.** ✔

## Scenario 7 — The seized laptop
A journalist's laptop is taken at a border and imaged.
- **Level 1–2:** full-disk encryption + powered-off device defeats casual
  imaging. ✔
- **Level 3:** compartmentalized qubes mean the image shows a minimal,
  unremarkable system; amnesic Tails shows nothing at all. ✔✔

## Scenario 8 — The cross-border subpoena
You are not a resident of the company's country, but your data is stored
there. A legal request reaches the provider; you are notified late or never.
- No level prevents lawful access to data a provider holds.
- **Level 3 mitigation:** E2EE providers, zero-knowledge storage, and data
  stored under jurisdictions aligned with your threat model. Partial ✔

## Scenario 9 — The poisoned update
A popular utility ships a compromised update through a supply-chain attack.
Thousands of machines run it overnight.
- **Level 2/3 habits:** delaying updates days for critical machines, signed
  and verifiable sources, layered isolation — the blast radius is contained
  to one compartment instead of the whole machine. ✔

## The pattern
Levels are not virtue tiers; they are **price tags**. Each stops a specific
class of scenario. Pick the scenarios that actually threaten *you*, and pay
only for those.
