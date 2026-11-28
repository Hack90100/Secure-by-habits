# Les acteurs de la menace : qui peut vouloir vos données, et pourquoi

Toutes les défenses n'ont de sens que face à un adversaire précis. Ce
document présente les acteurs, du plus courant au plus puissant, avec leur
capacité réelle, leurs motivations, la probabilité qu'ils vous ciblent, et
le niveau de ce guide qui suffit contre chacun.

## Le spectre des acteurs (du plus fréquent au plus rare)

### 1. Le script kiddie
**Qui :** débutant qui exécute des outils trouvés en ligne sans en
comprendre le fonctionnement. Capacité technique faible, patience nulle.

**Capacité :** attaques prêtes à l'emploi — bots de bourrage
d'identifiants, scans d'adresses IP, outils d'attaque Wi-Fi clé en main.

**Motivation :** prestige, ennui, défi.

**Vous cible-t-il ?** Non personnellement, mais vous êtes dans ses listes :
il balaie des milliers de cibles au hasard. Sa victime est celle qui
n'a pas appliqué les bases.

**Défense suffisante :** **niveau 1**. Mots de passe uniques + 2FA +
mises à jour suffisent à éliminer plus de 90 % des attaques automatisées.

### 2. Le criminel / groupe criminel organisé
**Qui :** professionnels motivés par l'argent, parfois structurés comme des
entreprises (ransomware-as-a-service, marchés de données volées).

**Capacité :** élevée et en croissance — ingénierie sociale de qualité,
campagnes d'hameçonnage sur mesure, maliciers commerciaux, achat de
bases de données de fuites.

**Motivation :** argent. Ransom, fraude bancaire, vente d'identités.

**Vous cible-t-il ?** Opportunistes par millions, personnellement s'ils
pensent que vous avez de la valeur (salarié d'entreprise, personne fortunée,
détenteur de cryptomonnaies).

**Défense suffisante :** **niveaux 1 et 2**. Clés matérielles (leur
hameçonnage ne peut pas les contourner), hygiène de récupération,
segmentation des identités, sauvegardes 3-2-1 contre le ransomware.

### 3. Le courtier en données et le tracker commercial
**Qui :** entreprises parfaitement légales qui agrègent vos données pour
les revendre ou les monétiser.

**Capacité :** massive, silencieuse, permanente — ils n'ont pas besoin de
pirater, vous donnez les données volontairement (fidélité, applications
gratuites, cartes bancaires, cookies).

**Motivation :** profilage marketing et revente.

**Vous cible-t-il ?** Tout le monde, en permanence.

**Défense suffisante :** **niveau 2**. Aliases e-mail, opt-outs, refus de
pistasage, lecture des étiquettes de confidentialité, navigateur durci.

### 4. Le harceleur / ex-partenaire / stalker
**Qui :** individu qui vous connaît déjà — c'est son principal avantage :
il connaît vos mots de passe possibles, vos réponses de sécurité, votre
numéro, vos habitudes.

**Capacité :** techniquement faible, mais positionnée : stalkerware
commercial, co-Comptes partagés, retraites/anciens cloud, proximité
physique.

**Motivation :** contrôle, jalousie, vengeance.

**Vous cible-t-il ?** Personnellement, pendant une période où vous êtes
vulnérable.

**Défense suffisante :** **niveau 1 en urgence** (changement de mots de
passe, audit des sessions/récupérations/appareils, vérification du
téléphone) + éléments de niveau 3 si la menace persiste (appareils et
identités séparés).

### 5. L'initié (collègue, employeur, membre de la famille)
**Qui :** personne ayant un accès légitime partiel — compte entreprise,
contrôle parental, accès physique au domicile.

**Capacité :** dépend de l'accès : parfois complet sur certains comptes,
presque nul sur le reste.

**Motivation :** intérêt professionnel, conflit, contrôle.

**Défense suffisante :** **niveaux 2 et 3**. Séparation stricte
pro/pre/privé (appareils et comptes distincts), chiffrement, vérification
des autorisations accordées, jamais de mélange des identités.

### 6. Le hacktiviste / communauté en ligne hostile
**Qui :** groupes ou individus motivés politiquement, capables de
doxxing, de campagnes de harcèlement coordonnées, parfois d'attaques
techniques simples.

**Capacité :** OSINT excellent (c'est leur arme principale), technique
variable.

**Motivation :** idéologie, scandalisation, conflit communautaire.

**Vous cible-t-il ?** Seulement si vous exprimez publiquement des opinions
qui fâchent, ou si votre pseudonyme tombe.

**Défense suffisante :** **niveaux 2 et 3**. Hygiène OSINT stricte,
séparation pseudonyme/réel, jamais de recoupement possible entre les deux
personas (voir docs/06-osint.md).

### 7. Les forces de l'ordre / procédure légale
**Qui :** agences étatiques agissant dans un cadre légal, dans votre pays
ou ailleurs.

**Capacité :** perquisitions, réquisitions aux fournisseurs, écoutes sous
autorisation. Puissante, mais encadrée et (en théorie) tracée.

**Motivation :** application de la loi, enquête.

**Vous cible-t-il ?** Seulement en cas de suspicion ou de témoignage
contre vous.

**Ce que la protection peut faire :** chiffrement (un appareil éteint
correctement chiffré ne peut pas être imagé utilement), fournisseurs
sans logs, compréhension du cadre juridique de chaque fournisseur
(juridiction). Elle **ne peut pas** rendre légalement inaccessible une
donnée que vous détenez en clair.

**Défense pertinente :** **niveau 3** (et conseil juridique — la
technique ne remplace pas le droit).

### 8. L'État / agence de renseignement (acteur étatique)
**Qui :** services de renseignement, unités militaires cyber, police
secrète selon les pays. Le sommet du spectre.

**Capacité :** quasi totale contre un individu : exploit zero-day,
compromission de la chaîne d'approvisionnement, interception réseau à
grande échelle, pression sur les fournisseurs (réquisitions ou
infiltration), surveillance physique, immunité juridique dans leur
juridiction.

**Motivation :** espionnage, contre-espionnage, contrôle des populations,
répression.

**Vous cible-t-il ?** Difficilement pour un citoyen ordinaire ; oui pour
journalistes, activistes, opposants, chercheurs, militaires, ou toute
personne jugée d'intérêt.

**Défense réaliste :** **niveau 3 complet et au-delà** — compartimentation
(Qubes), Tor, séparation matérielle des identités, discipline OPSC
constante. Même là : cela **augmente le coût de l'attaque**, il ne le
rend pas impossible. La vraie question est ce que vaut votre discrétion
face à leur intérêt.

## Tableau récapitulatif

| Acteur | Capacité | Motivation | Vous cible ? | Niveau suffisant |
|---|---|---|---|---|
| Script kiddie | Faible | Divertissement | Non (hasard) | 1 |
| Crime organisé | Élevée | Argent | Opportuniste | 1–2 |
| Courtier/tracker | Massive (légale) | Profilage | Tout le monde | 2 |
| Harceleur/ex | Faible mais positionnée | Contrôle | Personnellement | 1 (urgence) → 3 |
| Initié | Variable selon accès | Intérêt/conflict | Selon contexte | 2–3 |
| Hacktiviste | Moyenne (OSINT fort) | Idéologie | Si exposé | 2–3 |
| Police/justice | Élevée (encadrée) | Application de la loi | Si suspicion | 3 + juridique |
| État/renseignement | Quasi totale | Espionnage/pouvoir | Rare mais possible | 3 (coût ↑) |

## Le raisonnement à retenir

1. **Listez vos vrais adversaires** (fiche modèle de menace), pas les
   imaginaires.
2. **La majorité des gens n'affrontent que les acteurs 1 à 4** — et le
   niveau 1 ou 2 suffit pour l'essentiel.
3. **Un acteur plus puissant ne s'ajoute pas en plus :** il change la
   nature de la défense (isolation, identités séparées, discipline).
4. **Aucun acteur ne peut extraire une donnée qui n'existe pas** — la
   meilleure défense contre les plus puissants est de ne pas créer la
   donnée, ou de la garder hors ligne (voir niveau 3).
