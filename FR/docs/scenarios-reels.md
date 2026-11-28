# Scénarios réels : là où chaque niveau vous sauve

Des scénarios honnêtes, reliés à ce que chaque niveau de protection fait
réellement.

## Scénario 1 — Le mot de passe réutilisé
*Un forum utilisé en 2019 est piraté. Vous aviez réutilisé ce mot de passe
sur votre e-mail. Les attaquants se connectent, réinitialisent le mot de
passe de la banque, vident le compte.*
- **Niveau 1 :** mots de passe uniques + 2FA bloque l'attaque à l'étape de
  réinitialisation. ✔
- Sans ça : rien ne l'arrête. ✖

## Scénario 2 — Le SMS convaincant
*« Votre colis attend — payez 1,80 € de frais de douane. » Vous touchez le
lien, la page semble officielle, vous entrez vos coordonnées bancaires.*
Carte volée. Plus tard, les codes 2FA sont hameçonnés en temps réel.
- **Niveau 1 :** la règle de comportement (paiement inattendu + urgence =
  arnaque) suffit. 
- **Niveau 2 :** les clés matérielles ne peuvent physiquement pas être
  hameçonnées — la vérification d'origine échoue. ✔✔

## Scénario 3 — Le numéro de téléphone recyclé
Vous avez changé d'opérateur il y a des années. Votre ancien numéro a été
réattribué. La récupération de la banque le liste toujours.
- **SMS 2FA (palier 1) :** désormais une surface d'attaque, pas une
  défense. ✖
- **Hygiène de récupération niveau 2 :** l'audit retire les numéros morts ;
  les clés matérielles rendent le numéro sans importance. ✔

## Scénario 4 — Le dossier vendu
Votre carte de fidélité, application de sport et essais de streaming
gratuits ont construit en silence un dossier marketing. Il est vendu ; la
base de l'acheteur est piratée ; vos habitudes, votre adresse et des
données de santé adjacentes fuient ensemble.
- **Niveau 1 :** partiel (limite le traque au niveau des applications).
- **Niveau 2 :** alias, refus et opt-outs réduisent le dossier. ✔

## Scénario 5 — L'ex hostile ou le harceleur
Quelqu'un qui a eu votre téléphone veut savoir où vous êtes et avec qui
vous parlez. Stalkerware, accès aux comptes, écoute des photos en cloud.
- **Niveau 1 :** changez tous les mots de passe, 2FA, revue de la
  récupération et des appareils connectés — cela termine honnêtement la
  plupart des cas. ✔
- **Niveau 3 :** des appareils et identités séparés gardent position et
  contacts non corrélables même si une identité tombe. ✔✔

## Scénario 6 — La clé USB malveillante
Une clé USB « perdue » sur le parking. Branchée, elle tape des frappes
comme un clavier (BadUSB) et lance quelque chose.
- **Ne branchez jamais du matériel trouvé.** Jamais.
- Si votre travail exige de tester du matériel inconnu : uniquement dans
  une machine virtuelle/qube isolé, entrées clavier vers le domaine
  d'administration bloquées par règle. **Territoire niveau 3.** ✔

## Scénario 7 — L'ordinateur saisi
L'ordinateur d'un journaliste est saisi à une frontière et imagé.
- **Niveau 1–2 :** chiffrement complet + appareil éteint bat une image
  forensique ordinaire. ✔
- **Niveau 3 :** des qubes compartimentés montrent un système minimal et
  banal ; un Tails amnésique ne montre rien du tout. ✔✔

## Scénario 8 — La réquisition transfrontalière
Vous n'êtes pas résident du pays de l'entreprise, mais vos données y sont
stockées. Une demande légale parvient au fournisseur ; vous êtes informé
tard ou jamais.
- Aucun niveau n'empêche l'accès légal aux données qu'un fournisseur
  détient.
- **Atténuation niveau 3 :** fournisseurs E2EE, stockage sans connaissance,
  et données hébergées sous des juridictions alignées sur votre modèle de
  menace. Partiel ✔

## Scénario 9 — La mise à jour empoisonnée
Un utilitaire populaire embarque une mise à jour compromise dans une
attaque de chaîne d'approvisionnement. Des milliers de machines
l'exécutent du jour au lendemain.
- **Habitudes niveau 2/3 :** retarder de quelques jours les mises à jour
  critiques, sources signées et vérifiables, isolation en couches — le
  rayon de destruction reste confiné à un compartiment au lieu de toute la
  machine. ✔

## Le schéma d'ensemble
Les niveaux ne sont pas des vertus ; ce sont des **étiquettes de prix**.
Chacun arrête une classe de scénario précise. Choisissez les scénarios qui
menacent vraiment *vous*, et ne payez que pour ceux-là.
