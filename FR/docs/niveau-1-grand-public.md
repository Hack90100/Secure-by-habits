# Niveau 1 — Grand public : effort minimal, bénéfice maximal honnête

Objectif : une personne moyenne passe **une soirée** sur ceci et est
protégée contre la majorité des dangers réels : traque publicitaire, vol de
comptes, fouineurie ordinaire et arnaques simples. Pas de Linux, pas de
jargon, pas d'achat obligatoire (hormis éventuellement un gestionnaire de
mots de passe).

## 1. Couper ce qui téléphone (gardez votre système actuel)

### Windows
- Paramètres → Confidentialité et sécurité → Général : désactiver
  l'identifiant publicitaire et les expériences personnalisées.
- Paramètres → Confidentialité et sécurité → Diagnostics et commentaires :
  diagnostics au minimum requis, « expériences personnalisées » désactivé.
- Paramètres → Confidentialité et sécurité → Autorisations d'applications
  (position, caméra, micro, notifications) : retirer à chaque application
  qui n'en a pas besoin.
- Paramètres → Comptes : connexion avec un **compte local ou un compte
  Microsoft minimal**, refuser la synchronisation de l'historique
  d'activité.
- Désinstaller les logiciels préinstallés indésirables (« applications
  suggérées », essais tiers).

### macOS / iPhone / iPad
- Compte Apple → Confidentialité : désactiver la publicité
  personnalisée ; limiter le suivi (App Tracking Transparency → demander
  aux applications de ne pas suivre).
- Réglages → Confidentialité et sécurité → Analyses et améliorations :
  désactiver « Partager les analyses », « Améliorer Siri », Analyses
  iCloud.
- Service de localisation : revue par application ; Services système →
  Lieux significatifs désactivé.
- Safari : « Empêcher le suivi intersites » ACTIVÉ, « Masquer l'adresse IP
  des traceurs » ACTIVÉ.

### Connaissez les contreparties
Durcir un système grand public coûte de la commodité, et les entreprises
intègrent ce prix :

- **Exemple Apple :** modifier des appareils de confiance, questions de
  sécurité ou autres réglages sensibles du compte peut déclencher un délai
  d'attente (environ une heure, parfois plus), mesure anti-vol. Planifiez
  le durcissement de votre compte à un moment calme — pas à la caisse de
  l'aéroport.
- Désactiver la publicité personnalisée ne signifie **pas** moins de
  publicité — seulement une publicité non ciblée.
- Certaines fonctions d'applications se dégradent visiblement (remplissage
  automatique, synchronisation, suggestions « intelligentes »).

Aucun de ces points n'est une raison de sauter les réglages. C'est juste
l'étiquette de prix.

## 2. Une seule habitude de mot de passe
- Chaque mot de passe **alphanumérique, long et unique** : une phrase
  mémorisable, pas `MotDePasse123`, et jamais un mot de passe réutilisé.
- Si retenir des dizaines de mots de passe est impossible, utilisez un
  **gestionnaire de mots de passe** (Bitwarden, KeePassXC, ou les
  intégrés). Une phrase maître dans votre tête, tout le reste généré.
- Ne réutilisez jamais le mot de passe de votre e-mail principal. Votre
  compte e-mail est la clé maîtresse de tout le reste, via les réinitialisations.

## 3. Authentification à deux facteurs — le minimum qui marche déjà
- Activez la 2FA **partout d'important d'abord** : e-mail, banque, comptes
  sociaux.
- Pour une personne moyenne, **SMS ou application d'authentification
  (TOTP)** est déjà un progrès énorme par rapport à rien. Application plutôt
  que SMS quand c'est proposé — les attaques par échange de SIM visent les
  codes SMS.
- Consultez [secure-comptes](secure-comptes.md) quand vous
  voudrez aller plus loin (les clés matérielles sont une montée de niveau 2,
  pas obligatoire ici).

## 4. Conscience juridictionnelle (restons simples)
Si vous n'êtes pas résident du pays où une entreprise a son siège,
comprenez les conséquences pratiques :

- Une société incorporée aux États-Unis (Apple, Microsoft, Google…) peut
  être contrainte par la procédure légale américaine de remettre des
  données. Les non-résidents ont moins de protections procédurales quand
  les données sont sur le sol américain.
- Les grands États accèdent bien plus facilement aux données détenues par
  leurs champions nationaux qu'aux données d'un petit fournisseur étranger
  qui doit contester la demande dans une autre juridiction.
- Conclusion pratique de niveau 1, sans paranoïa : **préférez les
  fournisseurs établis dans votre région quand le fournisseur est digne de
  confiance, et sachez que les services gratuits des géants sont payés avec
  des données.** Inutile d'abandonner Apple demain ; il faut savoir à quoi
  vous êtes exposé.

## 5. Comportements gratuits
- Mises à jour activées, toujours. La plupart des compromissions réelles
  exploitent des failles déjà corrigées.
- Réfléchir avant de cliquer : demande de paiement inattendue + urgence =
  arnaque jusqu'à preuve du contraire.
- Des comptes différents pour des usages différents : un e-mail « propre »
  pour la banque, un autre pour les newsletters et les achats.

## Ce que le niveau 1 ne protège PAS
Attaques ciblées, examen forensique d'un appareil saisi, et tout ce que le
document scénarios marque « nécessite niveau 2/3 ». Soyez honnête là-dessus
et montez d'un cran si votre situation l'exige.
