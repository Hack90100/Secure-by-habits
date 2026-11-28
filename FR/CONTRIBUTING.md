# Contribuer

Les corrections, meilleurs scénarios et améliorations adaptées aux niveaux
sont bienvenues. Avant d'ouvrir une pull request :

## Règles de contenu

1. **Les conseils doivent être adaptés au niveau.** Ne poussez pas de
   solutions de niveau 3 dans les documents de niveau 1. L'effort et la
   protection coûtent tous deux quelque chose ; chaque niveau paie
   uniquement ce dont il a besoin.
2. **Chaque affirmation sur l'effet d'un réglage doit avoir été testée** sur
   au moins un système réel. Les commandes spécifiques à une plateforme non
   testées doivent être signalées comme non vérifiées dans le texte.
3. **Les scénarios doivent être réalistes.** Des cas extrêmes inventés sont
   moins utiles que des situations courantes.
4. **Pas de placement de produit.** Nommez les outils comme exemples, jamais
   comme obligations, toujours avec au moins une alternative.

## Hygiène des noms (obligatoire)

N'incluez jamais de vrais noms d'hôtes, de qubes internes, d'utilisateurs,
de ports ou de topologies réseau — les vôtres ni ceux de personne. Utilisez
des espaces réservés clairement aléatoires (`vm-a7k2`, `sys-vpn-b3x`,
`dvm-50jwq`). Une PR contenant des noms d'infrastructure plausibles sera
refusée.

## Règles pour les scripts

- Lecture seule par défaut. Afficher des données est acceptable ;
  exécuter, évaluer ou écrire ne doit jamais se produire implicitement.
- `bash -n` doit passer.
- Refuser root sauf si root est l'objet du script.
- Aucun accès réseau, sauf si c'est tout l'objet du script.

## Relisez votre propre PR avant de la soumettre

- Cherchez vos identifiants personnels dans votre diff.
- Affichez le rendu du markdown et lisez-le comme un inconnu le ferait.
- Vérifiez chaque fichier modifié pour des espaces réservés restés vides.
