# Procédure 3 — Niveau 3 : construire le laboratoire compartimenté

**Durée :** plusieurs sessions réparties sur une à deux semaines.
**Matériel :** une machine figurant sur la liste de compatibilité de
Qubes OS (HCL) — RAM généreuse (32 Go confortable) et grand SSD.
**Philosophie :** tout ce qui suit utilise des noms d'emplacement.
Générez VOS PROPRES noms aléatoires sur papier, gardez la correspondance
hors ligne et ne la publiez jamais. Renommer cache les noms ; ce n'est
pas un contrôle de sécurité en soi — le contrôle, c'est l'isolation que
chaque qube applique.

Tous les noms de qubes ci-dessous sont illustratifs (`vm-a7k2`, etc.).
Remplacez-les par les vôtres.

## Phase 1 — Système de base (jour 1)

1. Sauvegardez ce qui compte de la vie actuelle de la machine. Puis
   effacez tout : cette machine devient mono-usage.
2. Installez Qubes OS depuis une image ISO **vérifiée** : comparez
   l'empreinte (digest) à une source obtenue indépendamment de la page
   de téléchargement (miroir signé, autre chemin réseau). La cohérence
   au téléchargement n'est pas l'authenticité, mais sauter cette
   vérification suppose d'accepter consciemment le risque de chaîne
   d'approvisionnement.
3. À l'installation : activez le chiffrement complet LUKS avec une
   phrase de passe solide. Activez Secure Boot si la carte mère le gère.
4. Premier démarrage : mettez à jour intégralement chaque gabarit
   (`dnf update` dans chaque modèle) avant de construire quoi que ce
   soit par-dessus. Une base à jour, c'est le plancher.

## Phase 2 — Architecture réseau (jours 1–2)

```
sys-net → sys-firewall → [qubes de travail]
sys-net → sys-firewall → sys-vpn-b3x → [qubes sensibles au profilage]
sys-net → sys-firewall → sys-whonix-gw → [stations anonymes]
sys-net → sys-usb → [périphériques uniquement]
hors ligne : vm-notes-a7k2, vm-admin-x4q9 (netvm = aucune)
```

1. Gardez `sys-net` et `sys-firewall` minimaux : ils touchent
   l'extérieur, donc rien de personnel ne doit jamais y tourner.
2. Ajoutez un qube VPN pour la vie privée quotidienne, et les gabarits
   Whonix (passerelle + station) pour le compartiment Tor. Tor vit dans
   sa **propre** chaîne ; le dernier tunnel avant Internet décide de
   l'IP que la destination voit — voir
   `docs/04-niveau-3-avance.md`, section 5.
3. En cas de doute, vérifiez visuellement la chaîne :
   `qvm-ls --network`

## Phase 3 — Qubes de travail (jours 2–3)

Pour chaque compartiment de vie (admin perso, travail, finances,
pseudonyme), créez un AppVM dédié sur un **clone dédié** du gabarit :

```shell
qvm-clone fedora-40 tpl-work-9f2c
# installez le navigateur et les outils de travail dans tpl-work-9f2c,
# puis éteignez le gabarit,
qvm-sync-appmenus tpl-work-9f2c
qvm-create --class AppVM --template tpl-work-9f2c --label blue vm-work-9f2c
```

Règles intégrées à la conception :

- La banque n'arrive jamais dans le qube qui fait de la navigation
  occasionnelle.
- Les documents venant d'autres personnes s'ouvrent uniquement dans des
  qubes jetables :
  `qvm-prefs vm-work-9f2c default_dispvm ""` — chaque fichier non fiable
  reçoit son propre qube poubelle, détruit après lecture.
- Le qube de notes n'a jamais de réseau :

```shell
qvm-prefs vm-notes-a7k2 netvm ""
qvm-prefs vm-notes-a7k2 netvm
# ne doit rien afficher — vérifiez, ne supposez pas
```

## Phase 4 — Durcissement USB (jour 3)

1. Les périphériques USB passent uniquement par `sys-usb`. Les entrées
   clavier vers dom0 sont refusées par la règle de politique d'entrée ;
   vérifiez l'ordre de vos règles de refus :
   `sudo grep -rn 'qubes.Input' /etc/qubes/policy.d/`
   Les lignes `deny` doivent précéder toute règle permissive générale.
2. Avant de brancher un périphérique USB, vérifiez ce qu'il prétend
   être, depuis `sys-usb` :

```shell
for i in /sys/bus/usb/devices/*:*; do
  d=${i%:*}
  [ "$(cat $d/idVendor 2>/dev/null)" = <id-fabricant> ] &&
    echo "$i classe=$(cat $i/bInterfaceClass)"
done
```

   Les classes `02` et `0a` (communication / port série) sont attendues
   pour un appareil de type série. **Classe `03` (HID = clavier) sur un
   appareil inattendu : stop.** Un appareil capable de taper peut lancer
   des commandes dans le qube qui le reçoit.

## Phase 5 — Compartiment IA hors ligne (jour 4, schéma tirer-verrouiller)

Des modèles locaux sans exposer le laboratoire :

```shell
# 1. donnez temporairement un réseau au dvm de téléchargement
qvm-prefs dvm-model-b1e7 netvm sys-firewall

# 2. dans dvm-model-b1e7 :
ollama serve > /tmp/ollama.log 2>&1 &
ollama pull <modele>
du -sh ~/.ollama                 # notez la taille pour le volume privé
pkill ollama

# 3. reverrouillez — ne sautez JAMAIS cette étape
qvm-shutdown --wait dvm-model-b1e7
qvm-prefs dvm-model-b1e7 netvm ""
qvm-prefs dvm-model-b1e7 netvm   # ne doit rien afficher
```

Donnez au qube hors ligne récepteur assez de volume privé et de RAM :

```shell
qvm-volume extend vm-ai-c3d8:private 60GiB
qvm-prefs vm-ai-c3d8 memory 16000
qvm-prefs vm-ai-c3d8 maxmem 0
qvm-prefs vm-ai-c3d8 vcpus 4
```

Vérification quotidienne ensuite, dans le qube hors ligne :
`ping -c2 -W2 1.1.1.1` doit **échouer**. Si le ping réussit, le qube a
un chemin réseau : traitez-le comme un incident, pas comme une
anecdote.

## Phase 6 — Sauvegardes et entretien (jour 5, puis pour toujours)

1. `qvm-prefs <qube> include_in_backups False` uniquement pour les qubes
   que vous voulez vraiment exclure ; tout le reste relève des
   sauvegardes chiffrées de Qubes.
2. Une cible de sauvegarde hors ligne et une ailleurs : même règle
   3-2-1 qu'au niveau 2.
3. Après une sortie récente de quoi que ce soit de critique (gabarits,
   firmware, hyperviseur), attendez un peu et surveillez les rapports de
   la communauté avant de déployer partout — l'adoption retardée est une
   assurance bon marché contre les mises à jour empoisonnées.
4. Écrivez vos vérifications quotidiennes sur papier ou dans un qube
   hors ligne : qubes en marche, statut hors ligne, usage du pool. La
   suspicion est une fonctionnalité : enquêtez sur tout ce qui est
   inattendu au lieu de l'expliquer.

## Liste de vérification finale

- [ ] Chaque compartiment a son propre gabarit et son propre qube
- [ ] Les qubes de notes/admin n'affichent rien pour `netvm`
- [ ] Les règles de refus de la politique d'entrée précèdent toute
      règle permissive
- [ ] Chaque classe USB a été vérifiée avant son premier branchement
- [ ] Le compartiment IA a passé le test du ping qui doit échouer
- [ ] Une sauvegarde chiffrée existe et une restauration a réussi
- [ ] Votre correspondance de vrais noms de qubes n'existe que hors
      ligne
