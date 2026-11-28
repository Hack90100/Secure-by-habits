# Clés matérielles (YubiKey, Nitrokey) — pour les professionnels et les personnes à risque

Ce guide s'adresse à vous si vos comptes protègent des données
professionnelles, de l'argent, des sources ou une position publique —
bref, si un inconnu entrant dans vos comptes serait plus qu'un
désagrément. Tout le monde peut utiliser les paliers moins chers (codes
d'application) et ajouter une clé plus tard.

## Ce que c'est, en une phrase

Une **clé de sécurité matérielle** est un petit appareil physique qui
effectue vos connexions à votre place : un site ne peut l'accepter que
si l'adresse dans votre navigateur est le vrai site. Pas de clé, pas de
connexion — quelle que soit la qualité du mot de passe du voleur.

## Pourquoi ça bat tout le reste

**Exemple d'hameçonnage.** Une fausse page quasi parfaite de votre
fournisseur e-mail. Vous tapez votre mot de passe — il atterrit sur le
serveur du criminel. Avec des codes d'application, il vous demande aussi
le code suivant et se connecte aussitôt. Avec une clé matérielle, la
connexion **échoue automatiquement** : la clé voit que l'adresse est
fausse et refuse de parler. Vous avez fait une erreur humaine ; le
matériel l'a corrigée.

**Exemple de base de données volée.** Des criminels tiennent votre mot
de passe issu d'un piratage et l'essaient sur vos e-mails. Le site
exige la clé physique. Ils sont sur un autre continent. Bloqués.

**Exemple de logiciel malveillant.** Un ordinateur infecté peut voler
les mots de passe que vous tapez — il ne peut pas voler le secret
cryptographique à l'intérieur de la clé, parce qu'il ne quitte jamais
l'appareil.

## Procédure d'installation

1. **Achetez deux** clés directement chez le fabricant (YubiKey série
   Security ou Nitrokey ; environ 50–60 chacune). Toujours deux : une
   clé unique perdue vous exclut de tous les comptes qu'elle garde.
2. Enregistrez **les deux clés sur votre compte e-mail d'abord** —
   l'e-mail est le chemin de récupération de tout le reste. Puis :
   banque, compte du gestionnaire de mots de passe (voir le guide
   correspondant), comptes professionnels.
3. Gardez une deuxième méthode activée en secours (codes d'application)
   si le service le permet, et imprimez les codes de récupération.
   Papier, tiroir.
4. **Testez avant d'en dépendre :** déconnectez tout, connectez-vous
   avec la clé un, puis avec la clé deux. Les deux doivent marcher.
5. Retirez le SMS en 2FA des comptes qui ont maintenant une clé. Le SMS
   est le facteur le plus faible ; le garder, c'est garder la porte la
   plus faible ouverte.
6. Rangez la clé de secours loin de chez vous, ou dans une enveloppe
   scellée somewhere you control. N'y inscrivez jamais les noms des
   comptes qu'elle protège.

## Usage niveau 2 contre niveau 3

**Niveau 2 (prudent) :** deux clés, enregistrées sur les comptes
critiques, comme décrit ci-dessus. Une soirée.

**Niveau 3 (professionnel / paranoïaque) :** en plus —
- Utilisez le **mode defiant-réponse de la clé avec KeePassXC** pour que
  votre coffre de mots de passe local ne puisse pas s'ouvrir sans la
  clé physique.
- Gardez une clé utilisée **uniquement** pour les comptes à plus haute
  valeur, jamais transportée au quotidien ; si la clé quotidienne est
  perdue ou saisie, les comptes centraux restent scellés.
- Pensez à la forme NFC pour l'usage mobile, et au comportement faux
  code PIN : après plusieurs tentatives erronées, la clé exige une
  réinitialisation — un voleur obtient une brique, pas vos connexions.
- Là où les services le soutiennent, préférez les **identifiants
  résidents / passkeys** stockés sur la clé aux modes de second facteur
  plus simples : moins de traces sur les ordinateurs que vous utilisez.
- Vérifiez chez le fabricant quel firmware/modèle vous achetez ; certains
  anciens modèles ont eu des vulnérabilités connues — achetez du stock
  actuel, boutique officielle uniquement (habitude de chaîne
  d'approvisionnement du guide niveau 3).

## Limites à connaître

- Perdre les deux clés et épuiser les codes imprimés → récupération
  lente et pénible. La règle « deux clés, un tiroir » existe pour ça.
- Tous les services ne gèrent pas encore les clés matérielles. La 2FA
  par application reste le palier de secours.
- Une clé ne protège pas une session déjà ouverte sur un ordinateur
  compromis. Elle protège la connexion, pas la machine infectée.
