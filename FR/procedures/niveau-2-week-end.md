# Procédure 2 — Niveau 2 : un week-end

**Durée :** un week-end (6–10 heures réparties sur deux jours) + entretien
hebdomadaire. **Prérequis :** Procédure 1 terminée.
**Budget matériel :** deux clés de sécurité matérielles (ça vaut le coup —
c'est la plus grosse amélioration de sécurité de tout ce guide).

## Samedi matin — Clés matérielles (2 h)

1. Achetez **deux** clés FIDO2/WebAuthn (YubiKey série 5, Nitrokey…).
   Deux, pas une : perdre l'unique clé, c'est perdre tous les comptes
   qu'elle protège.
2. Enregistrez les deux sur vos comptes critiques, dans l'ordre :
   e-mail → banque → gestionnaire de mots de passe → comptes
   professionnels principaux.
3. Gardez le TOTP activé en secours là où les services le permettent.
4. Imprimez les codes de récupération. Tiroir physique, pas de capture
   d'écran.
5. Retirez le SMS en 2FA des comptes qui ont maintenant une clé.
6. Testez : déconnectez tout, reconnectez-vous avec la clé. Puis
   reconnectez-vous avec la *deuxième* clé. Les deux doivent fonctionner
   **avant** que vous en dépendiez.

## Samedi après-midi — Navigateur et séparation d'identité (2–3 h)

1. Installez **Mullvad Browser** (ou durcissez Firefox : uBlock Origin,
   résistance au fingerprinting). Ce sera votre navigateur
   « recherches / achats / quasi-anonyme ».
2. Votre navigateur quotidien connecté reste séparé. Ne vous connectez
   **jamais** à un compte personnel depuis le navigateur du côté anonyme.
3. Mettez en place des **alias e-mail** (SimpleLogin, addy.io, ou Masquer
   mon adresse d'Apple). Dorénavant, chaque nouvelle inscription reçoit un
   alias unique.
4. Migrez progressivement : la prochaine fois que vous touchez un ancien
   compte, passez son e-mail en alias. Pas besoin de migration en bloc.
5. Rituel hebdomadaire, rappel d'agenda : vider les cookies du navigateur
   anonyme.

## Dimanche matin — VPN et exposition des données (2 h)

1. Choisissez un fournisseur VPN audité, sans logs (Mullvad, Proton VPN,
   IVPN). Comprenez votre achat : votre FAI ne voit plus vos destinations ;
   le fournisseur VPN, lui, les voit. Ce n'est **pas** de l'anonymat — les
   comptes connectés vous identifient.
2. Installez-le sur les appareils où le profilage par le FAI compte. Payez
   avec le moyen le plus anonyme que le fournisseur accepte, si ça compte
   pour vous.
3. Rappel trimestriel d'agenda : recherchez votre nom et vos pseudonymes
   principaux. Notez ce qui remonte. C'est votre surface d'attaque publique.

## Dimanche après-midi — Sauvegardes et entretien (2–3 h)

1. Appliquez la règle **3-2-1** : trois copies des données importantes,
   deux supports différents, une copie hors ligne / ailleurs.
2. Chiffrez chaque sauvegarde : FileVault / BitLocker / LUKS sur tout le
   disque, ou conteneurs VeraCrypt pour les disques d'archive.
3. **Testez la restauration d'un fichier.** Une sauvegarde non testée est
   un espoir, pas une sauvegarde.
4. Audit des cartes de fidélité et applications : supprimez ce que vous
   n'avez pas ouvert depuis trois mois ; refusez le pistage par carte de
   fidélité quand la remise est négligeable.
5. Passe des opt-outs (une heure, répétitif, rentable) : formulaires de
   désinscription des grands courtiers en données de votre juridiction,
   drapeaux « ne pas vendre », réinitialisation des préférences
   publicitaires des grandes plateformes.

## Piste optionnelle — apprendre Linux sans engagement

- Installez Fedora ou Debian dans une machine virtuelle (VirtualBox,
  GNOME Boxes).
- Utilisez-la un mois pour la navigation et les documents.
- L'objectif est la littératie, pas la conversion : gestionnaires de
  paquets, ce qui tourne au démarrage, ce que donne un système sans
  télémétrie. Si ça prend, revenez au niveau 3 ; sinon, vous aurez appris.

## Vérification

- [ ] Les comptes critiques s'authentifient avec des clés matérielles
      (les deux clés testées)
- [ ] Des alias e-mail existent pour toutes les inscriptions à partir
      d'aujourd'hui
- [ ] Le VPN est actif sur les appareils principaux
- [ ] Un test de restauration de sauvegarde a réussi
- [ ] Les opt-outs courtiers/plateformes ont été envoyés
- [ ] L'agenda contient : vidage des cookies hebdomadaire, auto-OSINT
      trimestriel

Ce que vous n'avez toujours pas : protection contre la saisie d'appareil,
les attaques réseau ciblées ou les chaînes d'approvisionnement compromises.
Ce sont des sujets de niveau 3.
