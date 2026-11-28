# Guide de durcissement de la vie privée

Un guide pratique à trois niveaux pour protéger votre vie numérique — de
« l'effort minimal » jusqu'à l'isolation compartimentée complète.

Ce n'est ni une publicité pour des produits, ni une liste universelle.
Le guide est structuré par **niveau de compétence**, car la plus grosse
erreur consiste à sauter directement vers un système paranoïaque que l'on
abandonne en une semaine.

## Les trois niveaux

| Niveau | Pour qui | Effort | Guide |
|--------|----------|--------|-------|
| 1 — Grand public | Personne moyenne, effort minimal, garde son système | ~1 soirée | [niveau-1-grand-public](docs/niveau-1-grand-public.md) |
| 2 — Prudent | Veux beaucoup plus, sans mur d'apprentissage | ~1 week-end | [niveau-2-prudent](docs/niveau-2-prudent.md) |
| 3 — Avancé | Prêt à changer entièrement sa façon de calculer | continu | [niveau-3-avance](docs/niveau-3-avance.md) |

## Guides

- **[Systèmes d'exploitation](docs/systemes-exploitation.md)** — Windows
  contre macOS contre Linux, plus Qubes OS et Tails : ce que chacun protège
  vraiment.
- **[Sécurité des comptes](docs/secure-comptes.md)** — échelle 2FA de
  SMS à clé matérielle, mots de passe, alias e-mail.
- **[OSINT](docs/osint.md)** — ce que des inconnus apprennent sur vous
  avec des données publiques, et pourquoi c'est important.
- **[Scénarios réels](docs/scenarios-reels.md)** — situations concrètes
  où chaque niveau vous protège (ou pas).

## Procédures (pas à pas, à suivre)

| Procédure | Niveau | Durée |
|---|---|---|
| [Première soirée](procedures/niveau-1-premiere-soiree.md) | 1 | 60–90 min |
| [Un week-end](procedures/niveau-2-week-end.md) | 2 | 6–10 h |
| [Laboratoire compartimenté](procedures/niveau-3-laboratoire-qubes.md) | 3 | ~1 semaine |
| [Blindage d'un compte](procedures/blindage-compte.md) | tous | 30 min chacune |

Commencez par la [fiche modèle de menace](docs/fiche-modele-menace.md),
puis choisissez votre niveau. Tous les termes sont définis dans le
[Glossaire](GLOSSARY.md).

## Ressources

- [Aide-mémoire des commandes Qubes](resources/aide-memoire-qubes.md)

## Le modèle de menace d'abord, les outils ensuite

Chaque recommandation suppose que vous vous êtes posé une question :
**« Contre qui est-ce que je me protège réellement ? »**

- Traqueurs publicitaires → le niveau 1 suffit.
- Vol de comptes, bourrage d'identifiants → niveaux 1 et 2.
- Personnes ciblées, journalistes, survivant·es d'abus, personnes sous
  surveillance → niveau 3, et lisez d'abord les scénarios.

Licence : MIT. Voir [LICENSE](LICENSE).
