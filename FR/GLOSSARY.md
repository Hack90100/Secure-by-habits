# Glossaire

Définitions en langage simple. Chaque terme utilisé dans ce guide est
expliqué ici pour éviter d'interrompre les documents.

**2FA (authentification à deux facteurs)** — se connecter avec quelque
chose *et* autre chose : mot de passe plus code, clé ou passkey.

**TOTP** — les codes à 6 chiffres tournants d'une application
d'authentification (Aegis, 2FAS, Google Authenticator). Reste sur votre
appareil ; usurpable par hameçonnage mais bien meilleur que le SMS.

**Passkey (clé d'accès)** — identifiant stocké par votre appareil ou votre
gestionnaire de mots de passe, lié à un site précis. Impossible à saisir
sur un faux site.

**Clé de sécurité matérielle** — clé physique USB/NFC (YubiKey, Nitrokey)
qui effectue elle-même la poignée de main de connexion. Insensible à
l'hameçonnage ; une base de données volée ne la contient pas.

**Échange de SIM (SIM swap)** — un attaquant transfère votre numéro sur sa
carte SIM pour intercepter les codes SMS. La raison du mauvais classement
du SMS en 2FA.

**Modèle de menace** — un énoncé simple de ce que vous protégez, contre
qui, et ce que vous acceptez de perdre. Point de départ des trois niveaux.

**OSINT (renseignement en sources ouvertes)** — rassembler des informations
sur quelqu'un depuis des sources publiques : moteurs de recherche, archives,
fuites de données, métadonnées photo.

**OPSEC (sécurité opérationnelle)** — les habitudes qui empêchent la
corrélation de vos activités : séparer les identités, limiter les traces,
comportement cohérent.

**Métadonnées** — des données *à propos* des données : coordonnées GPS
d'une photo, en-têtes d'e-mail, historique de révision d'un document.
Révèlent souvent plus que le contenu.

**Courtier en données (data broker)** — entreprise qui agrège et revend des
profils constitués d'applications, programmes de fidélité, registres
publics et historiques d'achat.

**Chiffrement de bout en bout (E2EE)** — vous et le destinataire seul·es
détiennent les clés ; le fournisseur ne peut pas lire le contenu.
Attention : les métadonnées (qui, quand, à quelle fréquence) peuvent rester
visibles du fournisseur.

**Fournisseur zéro-connaissance** — service incapable, par construction,
de lire les données utilisateurs même sous contrainte légale, car il ne
détient jamais les clés.

**Fingerprinting (navigateur)** — vous identifier par la combinaison unique
de vos polices, taille d'écran, réglages — même sans cookies.

**Attaque de la chaîne d'approvisionnement** — compromettre un logiciel (ou
matériel) *avant* qu'il ne vous parvienne (mise à jour empoisonnée), de
sorte que faire confiance à la source ne suffit pas.

**LUKS / BitLocker / FileVault** — chiffrement complet du disque pour
Linux / Windows / macOS. Rend un appareil éteint illisible sans la clé.

**TPM (Trusted Platform Module)** — puce qui ancre l'identité de la machine
et mesure le processus de démarrage ; sert à sceller les clés de
chiffrement.

**Attaque evil-maid** — manipulation physique d'un appareil (son firmware
de démarrage) quand il reste sans surveillance.

**Hyperviseur** — couche logicielle qui exécute des machines virtuelles
isolées (Qubes OS utilise Xen). Compromettre un invité ne compromet pas
les autres.

**Qube** — machine virtuelle dans Qubes OS. Les qubes `sys-*` fournissent
des services (réseau, USB), les `dvm-*` sont des gabarits jetables, les
autres sont des espaces de travail.

**Qube jetable (disposable)** — qube à usage unique créé pour une tâche
(ouvrir un PDF non fiable) et détruit ensuite.

**Netvm** — le fournisseur réseau d'un qube. Une netvm vide signifie que
le qube n'a aucun chemin réseau du tout.
