# Niveau 3 — Avancé : compartimentation, isolation et modèle de menace

Objectif : survivre à une attention ciblée. Ce niveau suppose que votre
adversaire peut être un individu compétent, un employeur, un acteur étatique,
ou les trois — et que vous avez accepté une friction quotidienne réelle en
échange.

## 1. L'isolation comme principe central

Ne faites confiance à aucune couche unique. Isolez par **compartiment** :

- **Différentes identités** ne se rencontrent jamais : pas le même
  utilisateur système, pas le même navigateur, pas la même route réseau,
  pas le même matériel si les enjeux le justifient.
- **Qubes OS** l'implémente au niveau de la machine avec l'hyperviseur Xen :
  - Chaque activité a son propre qube (machine virtuelle) : navigation,
    travail, banque, notes, téléchargements.
  - Le réseau vit dans des qubes dédiés ; un navigateur compromis ne peut
    pas observer silencieusement le trafic des autres.
  - Les qubes hors ligne ont leur netvm réglée sur *aucune* — vérifié,
    pas supposé.
  - Les périphériques USB passent par un qube matériel dédié ; les entrées
    clavier vers dom0 (le domaine d'administration) sont bloquées par
    règles.
  - Les jetables ouvrent les fichiers non fiables (PDF, images, liens) et
    sont détruits après usage.
- Schéma pratique (noms illustratifs — générez les vôtres) :
  `sys-net` → `sys-firewall` → qubes de travail ;
  `sys-net` → `sys-firewall` → `sys-vpn-b3x` → qubes sensibles au
  profilage ;
  `sys-net` → `sys-whonix-gw` (passerelle Tor) → stations anonymes ;
  hors ligne : `vm-notes-a7k2`, `vm-admin-x4q9`.
- **Whonix** (passerelle Tor + stations virtuelles) fournit la couche Tor
  quand vous avez besoin d'anonymat *à l'intérieur* d'un système
  compartimenté.
- **Tails** couvre le cas où même la persistance est inacceptable.

## 2. Matériel : TPM, démarrage sécurisé, réalité physique
- **TPM (Trusted Platform Module) :** puce qui ancre l'identité de la
  machine et atteste (mesure) la chaîne de démarrage. Utilisée pour sceller
  les clés de disque — les clés BitLocker ne sont libérées que si les
  composants de démarrage mesurent comme attendu.
- **Secure Boot / démarrage mesuré :** garantit que firmware et bootloader
  n'ont pas été remplacés silencieusement. Activez les deux ; sous Linux,
  associez-les au chiffrement complet LUKS.
- **Les menaces physiques battent le logiciel :** attaques evil-maid
  (firmware de démarrage modifié) et attaques cold-boot sont la raison pour
  laquelle la réponse est souvent « mauvais portable, mauvaise surface
  d'attaque ». Atténuations : swap chiffré, arrêt complet plutôt que
  veille, configurations à démarrage vérifié (Heads, sur du matériel
  spécifique), et ne jamais laisser l'appareil sans surveillance en zone
  hostile.
- Supposez les fouilles aux frontières. Éteignez complètement les appareils
  avant de traverser et voyagez avec un minimum de données.

## 3. Chaîne d'approvisionnement : l'attaque silencieuse moderne
Le logiciel et le matériel que vous installez ne valent que leur chemin
jusqu'à vous :

- Les sommes de contrôle servent à prouver la **cohérence**, pas
  l'authenticité — et beaucoup de projets ne publient ni l'une ni l'autre.
  Vérifiez par des sources indépendantes ; méfiez-vous des empreintes
  publiées à côté du téléchargement (tout attaquant capable d'échanger le
  binaire peut échanger l'empreinte).
- Préférez les projets à compilations reproductibles et sorties signées.
- Le firmware est du code aussi : mettez à jour router/ordinateur
  délibérément ; achetez du matériel de fabricants avec un historique,
  idéalement avec une chaîne de scellement que vous contrôlez (attention
  à l'achat).
- Les mises à jour fraîchement sorties méritent une courte quarantaine :
  attendez avant de mettre à jour les qubes critiques, surveillez les
  rapports d'incidents.

## 4. Compartimentation e-mail
L'e-mail est la colonne vertébrale identitaire de votre vie ; segmentez :

- Une adresse pour **l'identité administrative** (banque, impôts, médecin)
  — nom réel, jamais réutilisée ailleurs.
- Une pour **le travail**.
- Une (ou des alias) pour **le commerce**.
- Une ou plusieurs pour **l'identité pseudonyme** — créées via Tor/VPN,
  ne rien reliant au réel.
- Règle : une adresse enregistrée sur des services pseudonymes ne sert
  jamais à réinitialiser le mot de passe d'un service sous nom réel, et
  inversement.
- Auto-héberger son e-mail n'est pas nécessairement plus privé (journaux
  d'IP, délivrabilité) ; un fournisseur de confiance avec de bonnes
  pratiques est souvent le choix honnête.

## 5. Tor, correctement
- Utilisez **Tor Browser** — pas Mullvad Browser, pas de raccourcis « Tor
  sur VPN » sans comprendre l'ordre des tunnels (le dernier tunnel avant
  Internet décide de l'IP que la destination voit ; le VPN après Tor
  augmente le risque de corrélation, comme le prévient Whonix).
- Gardez l'identité Tor stérile : pas de connexions personnelles, taille
  de fenêtre par défaut, pas de documents ouverts dans le compartiment
  anonyme, sessions fermées après usage.
- Vérifiez votre chaîne avec check.torproject.org et un site de test de
  fuite ; vérifiez que les réponses DNS ne viennent pas de votre FAI.

## 6. Pistes à explorer (souvent oubliées)
- **La vérification plutôt que la confiance, partout :** y compris vos
  propres sauvegardes. Testez leur restauration, chiffrées et hors ligne.
- **Options de déniabilité :** volumes cachés (VeraCrypt), qubes leurre —
  utiles dans des modèles de menace étroits et précis ; dangereux si mal
  utilisés. Apprenez le droit de votre juridiction avant d'y compter.
- **OPSEC audio/visuel :** micro et caméra sont des risques indépendants
  du réseau ; déconnexion matérielle ou caches, et revue de ce que les
  objets connectés entendent.
- **Imprimantes, routeurs, IoT :** chaque appareil est un poste d'écoute et
  un vecteur de désanonymisation ; isolez-les sur leur propre segment.
- **Hygiène des métadonnées :** les photos portent le GPS ; les documents
  portent l'historique de révision ; des nettoyeurs existent, utilisez-les
  avant tout partage.
- **Espèces, séparation des personas, cohérence :** l'anonymat meurt par
  corrélation ; le pseudonyme qui fait ses courses avec votre carte de
  fidélité est le vôtre.
- **Amélioration possible à chaque niveau :** même les utilisateurs de
  niveau 1 gagnent avec les alias e-mail ; même les opérateurs de niveau 3
  ont besoin d'une relecture extérieure de leur configuration. Le durcissement
  isolé a son propre mode de défaillance : des erreurs que personne d'autre
  ne peut voir.

## 7. Les vérités inconfortables
- La vie privée parfaite n'existe pas. La compartimentation réduit le rayon
  de destruction, elle ne l'élimine pas.
- La discipline s'érode. Automatisez ce qui peut l'être (filtrage DNS,
  règles), simplifiez le reste.
- Une sécurité trop pénible est contournée par vous — le maillon faible —
  en quelques semaines. Construisez pour le niveau que vous tiendrez.
