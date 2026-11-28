# Niveau 2 — Prudent : protection réelle sans tout réinventer

Objectif : vous gardez votre système et votre vie, mais vous adoptez les
habitudes et outils qui font de vous une cible difficile pour le vol
d'identifiants, le profilage et les courtiers en données. Un week-end
d'installation, puis de l'entretien.

## 1. Sécurité des comptes : montée en gamme
- Passez les comptes critiques (e-mail, banque, gestionnaire de mots de
  passe, réseaux sociaux principaux) du SMS/TOTP aux **clés de sécurité
  matérielles** (FIDO2/WebAuthn — YubiKey, Nitrokey). Enregistrez **deux**
  clés : une sur votre trousseau, une rangée chez vous. Un ordinateur
  portable volé ne donne plus accès à vos comptes.
- Passez aux **passkeys** là où les services les proposent.
- Consultez [secure-comptes](secure-comptes.md) pour
  l'échelle complète.

## 2. Discipline de navigation
- Utilisez un navigateur qui ne fuit pas votre identité : **Mullvad
  Browser** (conçu pour ressembler à tous les autres utilisateurs) ou
  Firefox durci (résistance au fingerprinting, isolation first-party,
  uBlock Origin).
- Gardez un navigateur pour les comptes personnels connectés et **ne le
  mélangez jamais** avec la navigation anonyme. Les cookies et connexions
  relient les sessions ; une « fenêtre privée » sur le même navigateur ne
  cache pas votre IP.
- Pensez aux alias e-mail (SimpleLogin, addy.io, ou Masquer mon adresse
  d'Apple) pour que chaque service ait une adresse différente — une fuite
  chez un fournisseur ne peut plus être corrélée avec un autre.

## 3. VPN — ce que ça fait vraiment
- Un VPN déplace la confiance de votre FAI vers le fournisseur VPN : votre
  FAI voit du trafic chiffré vers le fournisseur ; le fournisseur voit vos
  destinations.
- Utile contre le profilage du FAI, l'espionnage du réseau local et les
  restrictions géographiques. **Pas** de l'anonymat : les comptes connectés
  vous identifient indépendamment de l'IP.
- Choisissez un fournisseur audité, sans logs, dans une juridiction
  correcte (Mullvad, Proton VPN, IVPN). Payez de la façon la plus anonyme
  possible si c'est important pour vous.
- Connaissez les limites : ça ne cache pas votre activité aux sites où vous
  vous connectez.

## 4. Apprendre à lire ce qu'une application ou un site collecte
C'est la compétence la plus rentable de ce niveau :

- Vérifiez les demandes d'autorisation : pourquoi une lampe torche aurait-
  elle besoin de vos contacts ?
- Parcourez les étiquettes de confidentialité des applications installées.
- Préférez les applications qui fonctionnent hors ligne ; accordez les
  autorisations temporairement quand le système le permet.

## 5. Habitudes d'entretien
- **Videz cookies/cache régulièrement** (une fois par semaine suffit) — ou
  mieux, utilisez des onglets cloisonnés / profils séparés pour presque ne
  plus avoir à le faire.
- **Sauvegardes — règle 3-2-1 :** trois copies, deux supports différents,
  une copie hors ligne ou ailleurs. Ransomwares et ordinateurs perdus
  tuent plus de projets de vie privée que les pirates. Chiffrez les
  sauvegardes (FileVault, BitLocker, LUKS, ou conteneurs VeraCrypt).
- Revue mensuelle des applications installées ; supprimez celles que vous
  n'utilisez plus.
- Recherchez votre propre nom une fois par trimestre : qu'est-ce qui est
  trouvable, et pouvez-vous demander une suppression ?

## 6. Courtiers en données et scraping
- Les géants construisent des dossiers à partir des applications, cartes de
  fidélité, registres publics et données d'achat — pour le marketing, et
  ces dossiers fuient vers tous leurs acheteurs.
- Résiliez où c'est possible : opt-outs des courtiers, droits RGPD/DMA,
  drapeaux « ne pas vendre », alias e-mail, refus du pistage par carte de
  fidélité — autant de réductions réelles.
- Comprenez que tout ce qui est public (profils, commentaires, photos) est
  aspiré par défaut. Supposez que vos anciens posts de forums sont attachés
  à votre nom pour toujours.

## 7. Goûter à Linux (optionnel, formateur)
Installez Fedora ou Debian dans une machine virtuelle ou sur un vieil
ordinateur, pour apprendre. À ce niveau c'est de la littératie : comprendre
ce qu'est un gestionnaire de paquets, ce qui tourne réellement sur votre
machine, à quoi ressemble un système sans télémétrie. Si ça prend, ça
devient votre système du quotidien ; sinon, vous aurez appris comment ça
marche.

## Ce que le niveau 2 ne protège PAS
Saisie d'appareil et forensique, compromission de la chaîne
d'approvisionnement, adversaires réseau avec accès physique. Pour ça,
voir le niveau 3.
