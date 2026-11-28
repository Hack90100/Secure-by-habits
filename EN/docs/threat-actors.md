# Threat actors: who can want your data, and why

Defenses only make sense against a specific adversary. This document lists
the actors, from the most common to the most powerful, with their real
capability, motivation, likelihood of targeting you, and the guide level
that is enough against each.

## The actor spectrum (most common to rarest)

### 1. The script kiddie
**Who:** a beginner running tools found online without understanding them.
Low technical skill, zero patience.

**Capability:** off-the-shelf attacks — credential-stuffing bots, IP
scanners, ready-made Wi-Fi attack kits.

**Motivation:** status, boredom, challenge.

**Do they target you?** Not personally, but you are in their lists: they
sweep thousands of random targets. Their victim is whoever skipped the
basics.

**Enough defense:** **Level 1**. Unique passwords + 2FA + updates stop
the vast majority of automated attacks.

### 2. The criminal / organized crime group
**Who:** professionals motivated by money, sometimes run like businesses
(ransomware-as-a-service, markets for stolen data).

**Capability:** high and growing — quality social engineering, tailored
phishing campaigns, commercial malware, purchased breach databases.

**Motivation:** money. Ransom, bank fraud, selling identities.

**Do they target you?** Opportunistically, by the millions; personally if
they think you are worth it (company employee, wealthy individual,
cryptocurrency holder).

**Enough defense:** **Levels 1–2**. Hardware keys (their phishing cannot
defeat them), recovery hygiene, identity segmentation, 3-2-1 backups
against ransomware.

### 3. The data broker / commercial tracker
**Who:** perfectly legal companies aggregating your data to resell or
monetize it.

**Capability:** massive, silent, permanent — they don't need to hack; you
volunteer the data (loyalty cards, free apps, bank cards, cookies).

**Motivation:** marketing profiles and resale.

**Do they target you?** Everyone, always.

**Enough defense:** **Level 2**. Email aliases, opt-outs, refusal of
tracking, reading privacy labels, hardened browser.

### 4. The stalker / ex-partner
**Who:** someone who already knows you — their main advantage: they know
your likely passwords, security answers, phone number, habits.

**Capability:** technically weak but well positioned: commercial
stalkerware, shared accounts, old clouds, physical proximity.

**Motivation:** control, jealousy, revenge.

**Do they target you?** Personally, during a period when you are
vulnerable.

**Enough defense:** **Level 1, urgently** (password changes, audit of
sessions/recovery/devices, phone check) + Level 3 elements if the threat
persists (separate devices and identities).

### 5. The insider (colleague, employer, family member)
**Who:** someone with legitimate partial access — company account,
parental controls, physical access at home.

**Capability:** depends on the access: sometimes complete on some
accounts, nearly nil on the rest.

**Motivation:** professional interest, conflict, control.

**Enough defense:** **Levels 2–3**. Strict work/personal/private
separation (distinct devices and accounts), encryption, review of granted
permissions, never mixing identities.

### 6. The hacktivist / hostile online community
**Who:** politically motivated groups or individuals, capable of doxxing,
coordinated harassment, occasionally simple technical attacks.

**Capability:** excellent OSINT (their main weapon), variable technique.

**Motivation:** ideology, scandal, community conflict.

**Do they target you?** Only if you publicly express views that anger
them, or if your pseudonym falls.

**Enough defense:** **Levels 2–3**. Strict OSINT hygiene, pseudonym/real
separation, no possible cross-correlation between the two personas (see
docs/06-osint.md).

### 7. Law enforcement / legal process
**Who:** state agencies acting within a legal framework, in your country
or elsewhere.

**Capability:** searches, provider subpoenas, wiretaps under
authorization. Powerful, but constrained and (in theory) traceable.

**Motivation:** law enforcement, investigation.

**Do they target you?** Only upon suspicion or testimony against you.

**What protection can do:** encryption (a properly powered-off encrypted
device cannot be imaged usefully), no-logs providers, understanding each
provider's legal jurisdiction. It **cannot** make data you hold in
plaintext legally unreachable.

**Relevant defense:** **Level 3** (and legal counsel — technology does
not replace law).

### 8. The state / intelligence agency
**Who:** intelligence services, military cyber units, secret police
depending on the country. The top of the spectrum.

**Capability:** near-total against an individual: zero-day exploits,
supply-chain compromise, mass network interception, pressure on providers
(subpoenas or infiltration), physical surveillance, legal immunity in
their jurisdiction.

**Motivation:** espionage, counterintelligence, population control,
repression.

**Do they target you?** Unlikely for an ordinary citizen; yes for
journalists, activists, dissidents, researchers, military, or anyone
judged of interest.

**Realistic defense:** **full Level 3 and beyond** — compartmentalization
(Qubes), Tor, hardware-level identity separation, constant OPSEC
discipline. Even then: this **raises the cost** of the attack, it does
not make it impossible. The real question is what your discretion is worth
against their interest.

## Summary table

| Actor | Capability | Motivation | Targets you? | Enough level |
|---|---|---|---|---|
| Script kiddie | Low | Fun | No (random) | 1 |
| Organized crime | High | Money | Opportunistically | 1–2 |
| Broker/tracker | Massive (legal) | Profiling | Everyone | 2 |
| Stalker/ex | Low but positioned | Control | Personally | 1 (urgent) → 3 |
| Insider | Varies with access | Interest/conflict | Context-dependent | 2–3 |
| Hacktivist | Medium (strong OSINT) | Ideology | If exposed | 2–3 |
| Police/legal | High (constrained) | Law enforcement | If suspected | 3 + legal |
| State/intelligence | Near-total | Espionage/power | Rare but possible | 3 (cost ↑) |

## The takeaway reasoning

1. **List your real adversaries** (threat model worksheet), not imaginary
   ones.
2. **Most people only ever face actors 1–4** — and Level 1 or 2 covers
   the essentials.
3. **A stronger actor is not added on top:** it changes the nature of the
   defense (isolation, separated identities, discipline).
4. **No actor can extract data that does not exist** — the best defense
   against the most powerful is not creating the data, or keeping it
   offline (see Level 3).
