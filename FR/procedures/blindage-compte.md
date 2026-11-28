# Procédure 4 — Blindage d'un compte (30 minutes chacun)

À exécuter pour chaque compte qui compte. Un compte par séance, pour ne
rien sauter. Fonctionne à tous les niveaux ; les étapes à clé matérielle
ne s'appliquent que si vous en avez (sinon, remplacez par les codes
d'application).

## Les 12 étapes

1. **Déconnectez toutes les sessions** — Paramètres → Sécurité →
   « déconnecter les autres appareils / sessions ». Notez toute session
   que vous n'expliquez pas.
2. **Changez le mot de passe** — unique, généré par le gestionnaire,
   16+ caractères.
3. **Auditez les méthodes de récupération** — numéros de téléphone et
   e-mails secondaires. Retirez chaque numéro mort et chaque vieille
   adresse. Un numéro périmé est une porte.
4. **Auditez les applications et autorisations connectées** — révoquez
   tout ce que vous ne reconnaissez pas ou n'utilisez plus. À répéter tous
   les six mois.
5. **Améliorez la 2FA** — codes d'application plutôt que SMS ; clé
   matérielle ou passkey si disponible. Enregistrez deux clés là où c'est
   pris en charge.
6. **Enregistrez les codes de récupération hors ligne** — imprimés, dans
   un tiroir. Jamais dans la boîte de réception de ce compte, jamais dans
   les notes en cloud du même compte.
7. **Revoyez les informations du compte** — champs du profil, date de
   naissance, visibilité du téléphone. Tout ce qui est visible nourrit
   l'OSINT ; minimisez ou falsifiez.
8. **Vérifiez les règles de transfert et filtres** — trace classique
   d'une prise de contrôle silencieuse : les attaquants ajoutent un
   transfert de courrier. Supprimez les règles inconnues.
9. **Vérifiez les moyens de paiement** — retirez les cartes stockées dont
   vous ne vous servez pas activement.
10. **Testez la connexion** — déconnectez-vous, reconnectez-vous à neuf,
    confirmez que la 2FA fonctionne.
11. **Posez un rappel de revue** — douze mois plus tard, pour refaire les
    étapes 1–10.
12. **Notez la date** — dans vos notes hors ligne : compte, date, niveau
    de 2FA. Rien d'autre sur le compte n'a à être écrit.

## Drapeaux rouges — situations qui imposent « blindez CE compte AUJOURD'HUI »

Un drapeau rouge est un signe que quelqu'un essaie peut-être déjà d'entrer
dans ce compte, ou le pourra bientôt. Quand vous en voyez un, ne mettez pas
le blindage sur une liste de choses à faire : asseyez-vous et exécutez les
12 étapes immédiatement. Voici à quoi ressemble chacun dans la vraie vie :

### 1. Un e-mail de notification de fuite concernant ce service

**À quoi ça ressemble :** « Nous avons récemment appris que des données
utilisateur ont été compromises » — du service lui-même, ou d'un service
comme HaveIBeenPwned vous signalant que le site a fui vos données.

**Pourquoi c'est urgent :** quand un site est piraté, la base de données
volée contient votre e-mail et peut-être votre mot de passe (même un ancien)
et vos réponses de sécurité. Les criminels achètent ces listes et rejouent
votre mot de passe partout ailleurs.

**Ce que ça implique concrètement :** si le mot de passe fuité était
réutilisé quelque part, considérez ce compte comme déjà pris. Changez le
mot de passe de ce compte maintenant, puis vérifiez partout où vous l'aviez
réutilisé.

### 2. Une alerte de connexion depuis un lieu où vous n'avez jamais été

**À quoi ça ressemble :** « Nouvelle connexion depuis Chrome sous Windows —
Buenos Aires, Argentine » alors que vous vivez à Zurich et utilisez un Mac.
Ou une session « iPhone 14 » alors que vous n'avez jamais possédé
d'iPhone.

**Pourquoi c'est urgent :** l'attaquant est *déjà dedans*. Les alertes de
connexion se déclenchent après une intrusion réussie, pas avant.

**Ce que ça implique concrètement :** exécutez les étapes 1 à 5 dans cet
ordre — déconnectez toutes les sessions, changez le mot de passe, retirez
les portes de récupération qu'il a pu ajouter, révoquez les applications
qu'il a pu autoriser, resécurisez la 2FA. Un attaquant dans une boîte
e-mail ajoute une règle de transfert pour recevoir vos futurs messages
(étape 8) et enregistre son propre numéro comme récupération (étape 3).
Délogez-le du bas vers le haut.

### 3. Un mot de passe que vous savez réutilisé ailleurs

**À quoi ça ressemble :** vous venez de remarquer que le mot de passe de
votre site de streaming est le même que celui de votre e-mail. Peut-être
avez-vous établi une liste après une notification de fuite et vu le même
mot de passe deux fois.

**Pourquoi c'est urgent :** les attaquants ne piratent pas site par site —
ils prennent un mot de passe fuité et l'essaient partout (le « bourrage
d'identifiants », credential stuffing). La réutilisation veut dire qu'une
seule fuite ouvre plusieurs portes avec la même clé.

**Ce que ça implique concrètement :** le compte le *plus important* du
lot passe d'abord — si e-mail et service de streaming partagent un mot de
passe, changez l'e-mail aujourd'hui, le streaming demain. L'e-mail est la
clé maîtresse : qui le contrôle peut réinitialiser tous vos autres mots de
passe.

### 4. Un compte qui peut réinitialiser les mots de passe d'autres comptes

**À quoi ça ressemble :** tout compte dont l'e-mail enregistré ou l'adresse
de récupération est un autre de vos comptes. En pratique : votre compte
e-mail, ou une vieille adresse qui renvoie encore vers votre boîte
principale.

**Pourquoi c'est urgent :** ces comptes ne sont pas des comptes, ce sont
des *clés*. Compromettre votre e-mail donne à l'attaquant un bouton
« réinitialiser le mot de passe » pour votre banque, vos réseaux sociaux,
votre stockage en cloud — tout. La plupart des prises de contrôle
n'attaquent jamais la cible directement ; ils entrent par l'e-mail qui
récupère la cible.

**Ce que ça implique concrètement :** si vous soupçonnez seulement la
compromission d'un tel compte, considérez chaque compte qu'il peut
récupérer comme compromis aussi : exécutez cette procédure sur le compte
de la chaîne de récupération d'abord, puis sur chaque compte qu'il peut
récupérer.

### Deux déclencheurs supplémentaires à traiter pareil

- **Vous avez perdu un appareil encore connecté** (téléphone volé,
  ordinateur vendu ou prêté sans déconnexion) — les sessions vivent sur
  l'appareil, l'étape 1 n'est donc pas négociable.
- **Un fournisseur annonce un incident de sécurité** avant même d'en
  confirmer la portée — blinder le compte vous coûte 30 minutes ; parier
  sur l'exhaustivité de leur annonce coûte plus cher.

### Pourquoi « aujourd'hui » et pas « ce week-end »

Les attaques tournent en automatique, pas aux horaires de bureau. Entre la
vente d'une base fuitée et des milliers de robots qui la rejouent, l'écart
se mesure en heures ou en jours. Les 12 étapes prennent une demi-heure ;
les dégâts d'une semaine d'attente peuvent demander des années de
nettoyage d'identité. Quand un drapeau rouge se déclenche, l'agenda perd.
