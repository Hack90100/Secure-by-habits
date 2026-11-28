# Privacy Hardening Guide

A practical, three-level guide to protecting your digital life — from
"zero-effort basics" to full compartmentalized isolation.

This is not a product pitch and not a one-size-fits-all checklist.
It is structured by **competence level**, because the biggest mistake people
make is jumping to paranoid setups they will abandon in a week.

## The three levels

| Level | Who it is for | Effort | Guide |
|-------|---------------|--------|-------|
| 1 — Everyday | Average people, minimum effort, keep your OS | ~1 evening | [level-1-everyday](docs/level-1-everyday.md) |
| 2 — Careful | People who want meaningfully more, without a learning curve wall | ~1 weekend | [level-2-careful](docs/level-2-careful.md) |
| 3 — Advanced | People willing to change how they compute entirely | ongoing | [level-3-advanced](docs/level-3-advanced.md) |

## Guides

- **[Operating systems](docs/operating-systems.md)** — Windows vs macOS
  vs Linux, plus Qubes OS and Tails: what each one is actually good for.
- **[Account security](docs/account-security.md)** — 2FA tiers from SMS
  to hardware keys, passwords, email aliases.
- **[OSINT](docs/osint.md)** — what strangers can learn about you from
  public data, and why it matters.
- **[Real-world scenarios](docs/real-world-scenarios.md)** — concrete
  situations where each level protects you (or doesn't).

## Resources

- [Qubes command cheat sheet](resources/qubes-command-cheatsheet.md)

## Threat model first, tools second

Every recommendation here assumes you asked yourself one question:
**"Who am I actually defending against?"**

- Tracking companies and ad networks → Level 1 is enough.
- Accounts takeover, credential stuffing → Levels 1–2.
- Targeted individuals, journalists, abuse survivors, people under
  surveillance → Level 3, and read the scenarios doc first.

License: MIT. See [LICENSE](LICENSE).
