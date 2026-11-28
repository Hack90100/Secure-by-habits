# Gestionnaires de mots de passe : local, pas dans le cloud — et pourquoi

**Notre recommandation : KeePassXC. Local. Gratuit. Sans compte, sans
cloud.**

## Pourquoi pas le cloud ?

Un gestionnaire en cloud place tous vos mots de passe sur les serveurs
d'une entreprise. Oui, ils sont chiffrés. Mais cette entreprise devient
une cible : une seule attaque réussie contre ses serveurs, un bug, un
initié, une réquisition légale — et le coffre de millions d'utilisateurs
tombe entre les mains d'attaquants ou d'autorités. C'est arrivé à de
grandes entreprises de gestion de mots de passe et à d'innombrables
services « sécurisés » avant elles.

La logique est la même que pour les courtiers en données du guide
simple : **une donnée stockée quelque part peut être volée quelque
part.** Un coffre local signifie que la seule copie est sur votre
machine. Rien à pirater à distance, parce qu'il n'y a rien en ligne à
attaquer.

Contrepartie à connaître honnêtement : avec un gestionnaire en cloud,
perdre son téléphone ne perd pas ses mots de passe. Avec un coffre
local, VOUS êtes responsable des sauvegardes. Ce guide les couvre.

## Pourquoi KeePassXC

- Gratuit et open source — des milliers d'yeux peuvent inspecter le code.
- Enregistre tout dans **un seul fichier chiffré** (le « coffre »). Ce
  fichier est un fichier normal : copiable sur une clé USB, un disque
  chiffré, un disque de sauvegarde.
- Fonctionne sur Windows, macOS, Linux ; applications compagnes sur
  téléphone (KeePassDX sur Android, Strongbox/KeePassium sur iOS).
- Aucune connexion internet nécessaire, jamais.

## Pour commencer (10 minutes)

1. Téléchargez KeePassXC **uniquement depuis le site officiel**
   (keepassxc.org). Vérifiez l'empreinte du téléchargement si vous
   pouvez — même habitude que pour tout logiciel.
2. Créez une nouvelle base de données. Ce fichier est votre coffre, par
   exemple `mes-mots-de-passe.kdbx`.
3. Fixez la phrase de passe maîtresse — voir les niveaux ci-dessous.
4. Commencez à ajouter vos comptes : laissez le générateur intégré
   créer des mots de passe longs et aléatoires. Changez d'abord les
   comptes les plus importants : e-mail, banque, connexion à
   l'ordinateur.

## Les sauvegardes (le devoir qui vient avec « local »)

Sans le cloud, le coffre vit là où vous le mettez. Donc :

- Copiez le fichier du coffre sur une clé USB chaque mois. Deux copies
  minimum.
- Gardez une copie hors de votre domicile si possible (tiroir au
  bureau, chez un proche).
- Si l'ordinateur meurt ET que toutes les copies sont perdues, les mots
  de passe sont perdus. Aucune hotline ne peut les récupérer. C'est le
  prix, et c'est le but.

## La phrase de passe maîtresse — plus elle est dure à deviner, plus le coffre est sûr

Le fichier du coffre est chiffré. Qui vole le fichier doit deviner votre
phrase maîtresse pour l'ouvrir. C'est la seule serrure. Trois niveaux :

**Niveau 1 — simple et efficace (tout le monde) :**
Quatre ou cinq mots courants sans rapport entre eux :
`riviere-cactus-telescope-lanterne-89`. La longueur bat la complexité :
bien plus solide que `P@ssw0rd!2026` et bien plus facile à retenir.
Technique : choisissez des mots au hasard dans un livre, ou laissez les
dés décider (cherchez « diceware »).

**Niveau 2 — découverte rendue plus difficile (personnes prudentes) :**
Six ou sept mots, et renforcez les réglages de hachage lent du coffre :
dans KeePassXC, Base de données → Sécurité de la base de données →
augmentez « utilisation mémoire » et « itérations » (par exemple
128 Mio, 10 itérations). Chaque tentative de devin devient plus lente —
un fichier volé demande des années de plus en force brute. Ne tapez
jamais la phrase sur un ordinateur emprunté. Écrivez un indice, pas la
phrase, et rangez-le loin du coffre.

**Niveau 3 — le plus haut (professionnel / paranoïaque) :**
Diceware de 7+ mots ; le fichier du coffre sur un volume chiffré
(VeraCrypt/LUKS) ou une clé USB chiffrée, elle-même gardée hors ligne ;
la base déverrouillée par **défiant-réponse via une YubiKey** (KeePassXC
le gère nativement) : le fichier ne peut même pas être ouvert sans la
clé physique ; et la phrase maîtresse consignée nulle part. Voir le
guide YubiKey pour cette configuration.

## Ce qu'un gestionnaire de mots de passe ne peut pas réparer

- Un enregistreur de frappe (keylogger) sur votre ordinateur capture la
  phrase maîtresse pendant que vous la tapez. Le logiciel malveillant
  bat le chiffrement — gardez le système propre.
- Quelqu'un qui regarde par-dessus votre épaule. Tapez-la en privé.
- L'oubli. Il n'y a pas de réinitialisation. D'où les sauvegardes du
  *fichier du coffre* — mais jamais de copie écrite de la *phrase*.
