# Contributing

Corrections, better scenarios, and level-appropriate improvements are
welcome. Before opening a pull request:

## Content rules

1. **Advice must be level-appropriate.** Do not push Level 3 solutions into
   Level 1 documents. Effort and protection both cost something; each level
   pays only for what it needs.
2. **Every claim about what a setting does must survive being tested** on at
   least one real system. Untested platform-specific commands must be marked
   as unverified in the text.
3. **Scenarios must be realistic.** invented worst cases are less useful than
   common ones.
4. **No product placement.** Name tools as examples, never as requirements,
   and always with at least one alternative.

## Naming hygiene (mandatory)

Never include real hostnames, internal qube names, usernames, ports, or
network topologies — yours or anyone else's. Use clearly-random placeholders
(`vm-a7k2`, `sys-vpn-b3x`, `dvm-50jwq`). A PR containing plausible real
infrastructure names will be rejected.

## Script rules

- Read-only by default. Printing or displaying data is fine; executing,
  evaluating, or writing must never happen implicitly.
- `bash -n` must pass.
- Refuse root unless root is the point.
- No network access unless the script's whole purpose is network access.

## Review your own PR before submitting

- Search your diff for personal identifiers.
- Render the markdown and read it as a stranger would.
- Check every file you touched for placeholders left unfilled.
