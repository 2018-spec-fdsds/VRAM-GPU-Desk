# VRAM GPU Desk 2.0

## Nouveautés de la version 2.0 — tableau de bord Turbo

Le tableau de bord **Turbo** associe des jauges de mémoire vidéo, de charge du GPU et de température à des mini-graphiques. Chaque ventilateur a son icône et sa vitesse en tr/min.

**Une ou deux cartes NVIDIA.** Suivez les mesures et leur évolution tout en réglant le refroidissement dans la même fenêtre. Chaque carte dispose de ses propres jauges et réglages. Les données de la RAM, du processeur et du bloc d’alimentation, si son suivi est activé, ne s’affichent qu’une fois.

**Intensité du courant aux connecteurs du bloc d’alimentation.** Avec un bloc compatible comme le MSI MPG Ai1300TS, le tableau affiche l’intensité la plus élevée parmi les broches ou, à défaut, l’intensité totale du connecteur. À **12 A**, une flamme orange apparaît. Au-delà de **12 A**, la flamme et les chiffres deviennent rouges. Ce repère visuel ne modifie ni les seuils matériels ni les réglages de protection.

_Les captures d’écran présentent des mesures simulées._

![Une carte NVIDIA · Graphite](images/turbo-2.0-graphite.png)

[Une carte NVIDIA · System](images/turbo-2.0-system.png)

![Deux cartes NVIDIA · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## Nouveautés de 1.29.1 — durée avec les dates réelles des processus Windows

**Durées des processus réels corrigées.** Le parseur accepte désormais le format de date Microsoft/.NET renvoyé par l’assistant Windows, ainsi que les horodatages ISO. Auparavant, une date de création Windows valide pouvait apparaître sous la forme **—** dans la colonne de durée.

Les règles restent identiques : les processus déjà actifs au démarrage de VRAM sont comptés depuis ce démarrage ; les suivants, depuis leur création. Heures et minutes, tri numérique et actualisation sans remise à zéro sont conservés. Le format natif d’identité et les actions sur les processus sont préservés.

Démonstration synthétique de la colonne corrigée, avec puissance de l’alimentation et courants des connecteurs activés.

**Comparer les instances d’une même application.** Pour celles lancées pendant la session VRAM actuelle, une durée plus longue aide à repérer celle démarrée en premier. Si les deux étaient déjà actives avant VRAM, leurs durées affichées sont identiques et ne révèlent pas leur véritable ordre de lancement.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## Nouveautés de 1.29 — durée dans la liste des processus GPU

**Heures et minutes pour chaque processus.** Une colonne distincte indique la durée de chaque application ou processus de service pendant cette session VRAM. Les processus déjà actifs sont comptés depuis le démarrage de VRAM ; les suivants, depuis leur propre création.

**Identité du processus et tri numérique.** Actualiser, filtrer ou trier ne remet pas le compteur à zéro. Les PID réutilisés sont distingués par l’identité du processus ; un même processus sur plusieurs GPU partage la même durée. Redémarrer VRAM lance un nouveau décompte. Une date de création absente ou invalide affiche **—**.

Pour les services, la valeur correspond au processus hôte, pas à un compteur indépendant pour un service redémarré dans un hôte partagé. Le contrôleur unifié de 1.28, la libération forcée de plusieurs lignes et les boutons rapides configurables sont conservés. Une fermeture forcée peut perdre le travail non enregistré.

Démonstration synthétique : colonne de durée et carte d’alimentation activée avec puissance et courants des deux connecteurs.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## Nouveautés de 1.28 — contrôleur unifié et suppression des doublons

**Un contrôleur commun aux modules.** `VRAM-Desk-Control.exe` regroupe température, ventilateurs, capteurs du bloc d’alimentation et état local de licence. Quatre EXE clients distincts disparaissent ; leurs canaux indépendants passent dans le Probe existant. L’interface Java démarre sans processus supplémentaire de l’empaqueteur (`win.norestart=true`).

**De 15 à 4 processus sur le système installé.** Avec une GPU NVIDIA et tous les modules, les processus confirmés sont l’interface, Probe, ControlTask et Control. Un contrôleur commun ne signifie pas que toute l’application tient dans un seul processus Windows. Les quatre anciennes tâches sont vérifiées puis migrées vers une tâche Control.

Les vérifications de chemin, de hachage, d’identité du processus et d’ACL, ainsi que la récupération, sont conservées. Deux sessions GPU et des pertes de connexion ont été testées avec des canaux isolés et des modèles ; le contrôle de la seconde GPU reste expérimental. La sélection multiple et les actions rapides de 1.27 sont conservées.

Les images montrent l’interface actuelle avec des valeurs synthétiques. Le nombre réel de processus a été vérifié séparément sur le système installé.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## Nouveautés de la version 1.27 — libérer plusieurs processus par le menu contextuel

**Plusieurs lignes, une action.** Sélectionnez une ou plusieurs lignes avec Ctrl/Shift, puis choisissez « Libérer de force la mémoire » par clic droit. L’action démarre immédiatement, sans confirmation. Le travail non enregistré peut être perdu.

**Instances exactes et services pris en charge.** Les instances de processus sélectionnées sont terminées. Les services pris en charge disposant de leur propre processus sont arrêtés par le gestionnaire de services Windows ; la réussite n’est confirmée qu’après la fin de l’instance d’origine. Les processus système protégés et les hôtes de services partagés restent protégés. Windows et le pilote peuvent libérer la VRAM ultérieurement : la valeur affichée ne baisse donc pas forcément aussitôt.

**Tableau plus compact et résultats visibles.** Les quatre anciens boutons sous le tableau sont retirés ; les boutons rapides configurables sont conservés. La sélection persiste après une actualisation si les mêmes instances sont encore présentes. Un compteur et les détails par ligne indiquent les actions réussies.

Démonstration avec des données synthétiques ; aucun processus réel n’a été terminé pour ces images.

![Graphite : menu contextuel](images/process-release-1.27-graphite.png)

[System : menu contextuel](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## Nouveautés de la version 1.26 — plafond de puissance et contrôle thermique plus stable

**Un plafond de puissance indépendant de la température cible.** Définissez une limite en watts avant la prochaine connexion au contrôle GPU. **0 = Auto** sélectionne 80 % de la limite de puissance courante relevée à la connexion, respecte la plage matérielle signalée par le GPU et conserve une limite déjà plus basse. Auto utilise la limite courante relevée, pas un profil RTX 5090 codé en dur.

**Un retour thermique natif plus rapide.** Le régulateur évalue la température toutes les **500 ms**, réduit plus rapidement la puissance et limite plus tôt les fréquences lorsque cela est pris en charge, puis les rétablit plus lentement. Une simple mesure périmée de l’interface ne recrée plus le régulateur. L’attente RPC est limitée à 3 secondes, le heartbeat de l’interface se produit toutes les 4 secondes et le heartbeat natif expire après 20 secondes ; les plafonds existants sont alors conservés. Cela ne garantit ni un contrôle indéfini, ni la récupération d’un pilote bloqué, ni une protection contre les transitoires d’alimentation. Le contrôle du second GPU reste expérimental.

**Couper une seule fois l’alarme actuelle du MSI MPG Ai1300TS.** Une case explicite envoie une commande unique via la fonction MSI existante **MSIPSU MUTE**, puis se réinitialise. Elle nécessite la DLL MSI Center installée dont le contrôle de hash est accepté par l’application. Ce n’est pas une coupure permanente ; la réactivation du son n’est pas vérifiée et une commande au résultat incertain n’est pas répétée automatiquement. Les protections existantes de l’appareil restent inchangées. L’arrêt effectif du buzzer n’a pas été vérifié physiquement.

**Limites de la validation.** Dans une réponse à un échelon simulée, le modèle atteignait un minimum de 400 W à 10 secondes au lieu de 40 ; il s’agit d’un exemple de modèle, pas d’une mesure sur GPU en charge. Sur la version 1.26 installée au repos, la relecture a confirmé un plafond de 460 W à partir d’une limite relevée de 575 W, avec maintien de la cible enregistrée de 73 °C. Cela confirme la configuration et sa relecture, pas l’efficacité du refroidissement en charge réelle. Les images d’interface ci-dessous utilisent des valeurs synthétiques de démonstration.

EXE Windows x64 (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP du programme d’installation (`VRAM-GPU-Desk-1.26-Installer.zip`)

![Commandes Graphite](images/control-1.26-graphite.png)

[Commandes System](images/control-1.26-system.png)

# VRAM GPU Desk 1.25

## Nouveautés de la version 1.25 — CPU et RAM dans la surimpression transparente

**Cinq jauges dans une surimpression compacte.** Après les trois jauges GPU, un petit espace sépare les jauges d’utilisation du CPU et de la RAM physique du système, exprimées en pourcentage. **COMP** est centré au-dessus de CPU et RAM. Le remplissage CPU est turquoise et celui de la RAM, vert citron. La taille et les polices des jauges GPU existantes sont conservées.

**Les mêmes mesures validées que sur le tableau de bord.** Les nouvelles jauges réutilisent la télémétrie CPU/RAM existante, sans ajouter de processus d’interrogation du matériel. Les mesures absentes, invalides ou périmées affichent **—**, au lieu d’un faux zéro.

**Un seul groupe ordinateur partagé avec deux GPU.** Avec deux cartes NVIDIA, COMP apparaît une seule fois à côté de la surimpression du premier GPU. La seconde carte conserve sa propre surimpression à trois jauges et sa position indépendante. Le contrôle du second GPU reste expérimental.

Le fond transparent, le contraste automatique du texte clair/sombre, la mise à l’échelle selon la hauteur d’écran, les positions enregistrées, le déplacement et le double-clic pour ouvrir l’application sont conservés. Les exemples ci-dessous utilisent des valeurs synthétiques de démonstration.


| Surimpression sur fond sombre | Surimpression sur fond clair |
| --- | --- |
| ![Surimpression sur fond sombre](images/overlay-cpu-ram-dark.png) | ![Surimpression sur fond clair](images/overlay-cpu-ram-light.png) |

[Deux surimpressions GPU et un seul groupe COMP partagé](images/overlay-two-gpus-1.25.png)

# VRAM GPU Desk 1.24

## Nouveautés de 1.24 — démarrage du contrôle GPU

Correction d’un problème de chemin de données protégées et de droits pouvant empêcher le démarrage du contrôle natif du GPU depuis le Planificateur de tâches Windows avec un environnement minimal. Les vérifications de propriétaire, d’accès et de récupération restent actives.


# VRAM GPU Desk 1.23

## Nouveautés de la version 1.23 — champs numériques compacts et contraste cohérent

**Sept champs numériques avec boutons −/+ horizontaux.** La température cible, le seuil d’avertissement de surchauffe, la cible de refroidissement au repos, le pourcentage minimal des ventilateurs, le seuil de charge GPU d’urgence, l’intervalle d’actualisation et l’échelle de l’overlay utilisent des champs compacts avec unités intégrées et un fin accent de couleur. La saisie au clavier et les limites dynamiques du modèle, y compris les limites matérielles signalées, sont conservées.

**Des champs cohérents dans les deux thèmes.** Les sélecteurs de langue, de thème et de GPU, la recherche et l’éditeur de boutons rapides adoptent le même style. System utilise des champs blancs avec texte sombre ; Graphite, des champs sombres avec texte clair. Les états de focus, de sélection et de désactivation ainsi que les listes déroulantes suivent le thème actif.

**Les seuils configurés plus élevés sont mis en évidence.** La température cible de régulation progressive s’affiche en rouge **au-dessus de 80 °C, donc dès 81 °C** ; le seuil d’avertissement de surchauffe, **dès 86 °C**. Cette couleur décrit le **seuil configuré**, et non la température actuelle du GPU ou une alarme thermique en cours. Les algorithmes de contrôle, les valeurs cible/avertissement par défaut de 78/85 °C et les préférences enregistrées ne changent pas. La récupération continue, le journal et les libellés de courant maximal d’une broche ou total du connecteur de la version 1.22 sont conservés.

[System — champs clairs](images/temperature-fields-light.png) · [Graphite — champs sombres](images/temperature-fields-dark.png)

Windows x64 EXE — `VRAM-GPU-Desk-1.23-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.23-Installer.zip`

# VRAM GPU Desk 1.22

## Nouveautés de la version 1.22 — récupération continue, journal et courants d’alimentation explicites

**Récupération continue du contrôle.** Tant que la récupération forcée est activée, les tentatives vérifiées se poursuivent sans limite de nombre : après 5, 10, 30, puis toutes les 60 secondes. Le dernier choix ACTIVÉ/DÉSACTIVÉ est conservé pendant l’arrêt et le redémarrage du contrôleur. L’avertissement non modal de perte de contrôle se ferme automatiquement uniquement après confirmation par une télémétrie récente. Les vérifications de propriété, d’arrêt complet du client précédent et des limites matérielles restent actives ; cela ne garantit pas un contrôle exclusif face à MSI Afterburner ou à un autre régulateur.

**Journal de l’application.** Un bouton dédié ouvre les événements de perte, récupération et nouvelle tentative par GPU, ainsi que les états initiaux et modifications de toutes les cases liées au contrôle. Chaque entrée comprend les heures UTC et locale. Les températures sont enregistrées à partir de **78 °C**, à chaque changement ultérieur en degrés entiers, puis lors du retour sous 78 °C. La fenêtre affiche jusqu’à 500 événements de la session en cours. Les fichiers UTF-8 restent locaux dans `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, avec rotation à 2 MiB et cinq archives.

**Courant maximal d’une broche ou total du connecteur.** Pour chacun des deux ports physiques d’alimentation GPU au maximum, la carte affiche le plus élevé des courants individuels disponibles dès qu’au moins une valeur est connue, même avec des données partielles. Sans lecture individuelle, elle affiche le courant total mesuré du connecteur. Les libellés distinguent explicitement **maximum** et **total**. Les capteurs inconnus restent à — ; un zéro mesuré reste zéro. Les infobulles conservent les valeurs individuelles et le total lorsqu’ils sont disponibles. Le courant d’un rail ne remplace pas une mesure de connecteur.

**Mise à jour d’une ancienne installation 1.9.** Une copie située dans LocalAppData peut continuer de fonctionner alors que 1.22 est correctement installée dans Program Files : l’ancienne interface semble alors dépourvue des nouvelles options. Avant l’installation, quittez l’ancienne copie par son menu de notification ; ensuite, utilisez le raccourci actuel du menu Démarrer et vérifiez **v1.22**. Si un raccourci vise encore l’ancien dossier, ouvrez la copie installée dans Program Files et corrigez le raccourci. Une ancienne fenêtre encore ouverte ne signifie pas que les nouveaux paramètres ont été supprimés.

Windows x64 EXE — `VRAM-GPU-Desk-1.22-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.22-Installer.zip`

# VRAM GPU Desk 1.21

## Nouveautés 1.21 — alimentation facultative et contraste automatique

**Disposition facultative.** Si la surveillance est désactivée ou si aucune alimentation compatible n’est détectée, sa carte est masquée et les autres utilisent la largeur disponible, sans emplacement vide. Après détection d’une alimentation, sa carte reste visible avec des tirets lorsque les mesures sont temporairement indisponibles.

**Tableau de bord plus compact.** La carte « Temps avec VRAM > 50 % » a été retirée des vues à un et deux GPU. Le classement des applications sur 30 jours et l’historique enregistré sont conservés.

**La surveillance de l’alimentation est désactivée par défaut.** Une case distincte ajoute une carte indiquant la puissance de sortie disponible et les courants de deux connecteurs GPU réels au maximum. Les valeurs absentes ou périmées affichent — ; les courants des rails ne sont pas assimilés à ceux de connecteurs individuels. Le composant protégé de lecture seule s’installe lors de la configuration UAC unique et n’acquiert aucun contrôle GPU.

**La compatibilité dépend du modèle.** La lecture a été vérifiée sur MSI MPG Ai1300TS. Ai1600TS est qualifié par protocole. Certains Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS et, en complément, NZXT E ont passé des tests synthétiques ; leur validation matérielle reste à faire. Corsair fournit des watts mesurés, le total Thermaltake est explicitement calculé ; NZXT fournit les rails sans inventer de total. be quiet! Dark Power Pro 14 IO a été étudié ; aucun lecteur n’est qualifié pour Seasonic OptiGuard ou ASUS. Aucune prise en charge globale des six marques n’est annoncée. Voir [compatibilité des alimentations](docs/psu-compatibility.md).

**Le contraste automatique du texte est activé par défaut.** Le texte s’adapte au fond ; désactivez cette option pour choisir manuellement un texte clair ou sombre. Transparence, indicateurs compacts, deux superpositions NVIDIA distinctes, double-clic vers la fenêtre, positions et couleurs/sons de température sont conservés.

Les captures graphite utilisent des données synthétiques, alimentation comprise. Les réglages GPU, actions sur les processus, modes d’urgence et choix enregistrés sont conservés.

Windows x64 EXE — `VRAM-GPU-Desk-1.21-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.21-Installer.zip`
