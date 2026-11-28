# Sécurité des comptes : l'échelle des niveaux

## Paliers d'authentification (du plus faible au plus fort)

| Palier | Méthode | Protège contre | Coût |
|---|---|---|---|
| 0 | Mot de passe seul | Rien de significatif | — |
| 1 | 2FA par SMS | Attaquant faible, fuites de mots de passe | Risque d'échange de SIM |
| 2 | Application TOTP (Aegis, 2FAS…) | Fuites + échange de SIM | Codes de secours à garder |
| 3 | Passkeys | Hameçonnage + tout ce qui précède | Nécessite un écosystème compatible |
| 4 | Clés de sécurité matérielles (FIDO2/WebAuthn) | Hameçonnage, vol à distance, échange de SIM | Acheter 2 clés |

Règles pour tous les paliers :
- **Deux** clés matérielles enregistrées (une sur vous, une dans un
  tiroir). Perdre l'unique clé sans secours, c'est l'exclusion de tous les
  comptes qu'elle protège.
- Codes de récupération stockés hors ligne (imprimés, en lieu sûr),
  jamais dans votre boîte e-mail.
- Ordre d'importance : **e-mail principal d'abord** (il réinitialise tout
  le reste), puis banque, puis gestionnaire de mots de passe, puis
  réseaux sociaux.

## Mots de passe
- Long et unique bat complexe et réutilisé : une phrase de passe de quatre
  ou cinq mots, ou une chaîne générée de 20 caractères, différente sur
  chaque site.
- Gérés dans un gestionnaire (Bitwarden, KeePassXC, 1Password). La phrase
  maître est la seule à mémoriser.
- Alphanumérique minimum partout où le gestionnaire n'est pas possible
  (rare).
- Ne stockez jamais les mots de passe dans un navigateur synchronisé à un
  compte que vous jugez sensible aux niveaux supérieurs.

## Comptes sociaux et professionnels
- Professionnels : clé matérielle ou passkey, alias pour les
  inscriptions, aucune question de récupération contenant des infos
  personnelles (les réponses sont de l'OSINT).
- Sociaux : TOTP par application au minimum, revue des applications
  connectées deux fois par an, listes d'abonnés et vieux posts masqués,
  audit des photos où vous êtes identifié — elles constituent votre surface
  OSINT autant que vos propres publications.
- Désactivez ce que vous n'utilisez pas. Les comptes dormants sont le
  combustible des fuites.

## La récupération fait partie de la sécurité
Le compte le plus solide meurt par un chemin de récupération faible : un
numéro recyclé, une « date de naissance » publique depuis 2014, un e-mail
de récupération qui n'a lui-même aucune 2FA. Auditez la chaîne de
récupération, pas seulement la connexion.
