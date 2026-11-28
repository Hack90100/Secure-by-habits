# Procédure 1 — Niveau 1 : la première soirée

**Durée :** 60–90 minutes. **Matériel :** vos appareils actuels.
**Résultat :** traque réduit, comptes nettement plus difficiles à prendre
d'assaut. Suivez dans l'ordre ; ne sautez pas les étapes comptes pour les
étapes réglages.

## Étape 1 — Audit des mots de passe (20 min)

1. Ouvrez votre fournisseur e-mail. Vérifiez **Paramètres → Sécurité →
   activité récente / appareils connectés**. Déconnectez tout ce que vous
   ne reconnaissez pas.
2. Vérifiez si le mot de passe de votre e-mail principal est réutilisé
   ailleurs. Si oui, changez-le **maintenant**, pour une longue phrase de
   passe (quatre ou cinq mots sans rapport entre eux).
3. Installez un gestionnaire de mots de passe (Bitwarden ou KeePassXC).
   Placez-y vos cinq comptes les plus importants et laissez-le générer un
   mot de passe unique pour chacun. Faites le reste sur la semaine — un ou
   deux par jour.

## Étape 2 — Authentification à deux facteurs (20 min)

Activez la 2FA dans cet ordre exact (du plus critique au moins critique) :

1. E-mail principal (il déverrouille tout le reste via les
   réinitialisations)
2. Banque / paiements
3. Compte du gestionnaire de mots de passe
4. Comptes sociaux principaux

Utilisez une application d'authentification si proposée ; le SMS si c'est
la seule option. **Enregistrez les codes de récupération ailleurs que dans
votre boîte de réception** — imprimez-les ou rangez-les dans un tiroir.

## Étape 3 — Réglages du téléphone (20 min)

### iPhone/iPad
- Réglages → Compte Apple → Confidentialité : désactiver la publicité
  personnalisée.
- Réglages → Confidentialité et sécurité → Suivi : refuser par défaut les
  nouvelles applications.
- Réglages → Confidentialité et sécurité → Analyses et améliorations :
  tout DÉSACTIVÉ.
- Réglages → Confidentialité et sécurité → Service de localisation : revue
  par application ; Services système → Lieux significatifs DÉSACTIVÉ.

### Android
- Paramètres → Confidentialité : désactiver la personnalisation des annonces
  / réinitialiser l'identifiant publicitaire.
- Paramètres → Sécurité : Play Protect actif ; revoir les autorisations
  (Paramètres → Confidentialité → Gestionnaire d'autorisations) et retirer
  caméra/position/microphone à tout ce qui n'en a pas clairement besoin.

## Étape 4 — Réglages de l'ordinateur (20 min)

### Windows
- Paramètres → Confidentialité et sécurité → Général : identifiant
  publicitaire DÉSACTIVÉ.
- Diagnostics et commentaires : minimum requis ; expériences
  personnalisées DÉSACTIVÉES.
- Gestionnaire d'autorisations : même revue que sur le téléphone.

### macOS
- Réglages Système → Confidentialité et sécurité → Analyses : tout DÉSACTIVÉ.
- Safari → Empêcher le suivi intersites ACTIVÉ, masquer l'adresse IP des
  traceurs ACTIVÉ.

## Étape 5 — Connaissez les contreparties avant de les subir

- Certaines plateformes retardent les modifications sensibles du compte à
  titre anti-vol — Apple peut par exemple imposer un délai d'attente
  (environ une heure, parfois plus) sur un changement de réglage de
  sécurité. Faites ces changements tranquillement à la maison, pas cinq
  minutes avant d'avoir besoin de l'appareil.
- Désactiver la publicité personnalisée ne réduit pas le nombre de
  publicités, seulement leur ciblage.
- Attendez-vous à ce que certaines fonctions se dégradent (synchronisation,
  remplissage automatique, suggestions « intelligentes »).

## Étape 6 — Règles de comportement (permanentes, aucun réglage requis)

- Les mises à jour s'installent automatiquement, toujours.
- Message inattendu demandant un paiement ou des identifiants = arnaque
  jusqu'à preuve du contraire, surtout avec urgence (« votre compte sera
  fermé »).
- Deux adresses e-mail au minimum : une pour la banque et l'administration,
  une pour les achats et les newsletters.
- Avant de répondre à une « question de sécurité » en ligne, rappelez-vous :
  la vraie réponse est peut-être déjà publique. Mentez de façon cohérente
  (notez le mensonge dans les notes de votre gestionnaire de mots de passe).

## Vérification

Vous avez terminé quand tout ceci est vrai :
- [ ] Le mot de passe e-mail est unique et fait 15+ caractères
- [ ] E-mail, banque et gestionnaire de mots de passe ont la 2FA
- [ ] Les codes de récupération existent hors ligne
- [ ] La personnalisation publicitaire est désactivée sur téléphone et
      ordinateur
- [ ] Les autorisations de position ont été revues sur chaque appareil

Total : une soirée. Arrêtez-vous là, sauf si la
[fiche modèle de menace](../docs/fiche-modele-menace.md) vous a poussé
au-delà du niveau 1.
