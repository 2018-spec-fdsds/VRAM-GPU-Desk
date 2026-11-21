# VRAM GPU Desk 1.24

## Nouveautés de la version 1.24 — période de 60 jours et activation hors ligne de l’appareil

**Activation dans le style de l’application.** Le rappel et la fenêtre d’activation utilisent les polices de l’application et les thèmes Graphite/clair, avec une action Activer bien visible. La demande générée de 20 caractères reste affichée dans sa propre ligne avec Copier et Enregistrer ; l’enregistrement en TXT UTF-8 est facultatif. Le champ de réponse accepte également une clé de 20 caractères.

**Chemin de l’état protégé et démarrage du contrôle corrigés.** L’état d’activation utilise le dossier Windows canonique des données communes à l’ordinateur, même lors du lancement par une tâche planifiée avec un environnement minimal. Cela corrige une erreur de chemin relatif et de droits pouvant bloquer le contrôle natif du GPU. Les vérifications de propriétaire, d’accès et de récupération restent actives ; cela ne donne pas de contrôle exclusif face aux autres utilitaires GPU.

**60 jours à partir du premier lancement pris en charge sur cet ordinateur.** La période débute lorsqu’une édition intégrant l’activation est exécutée pour la première fois sur l’appareil, sans utiliser d’anciens journaux non vérifiés. La date de départ locale protégée est conservée lors des mises à jour ordinaires et des désinstallations/réinstallations. Une mise à jour seule ne relance pas les 60 jours et n’arrête pas les rappels après expiration.

**Des rappels sans restrictions fonctionnelles.** Après la période, toutes les fonctions restent disponibles. Lorsque l’application fonctionne, un rappel localisé et non modal apparaît au moins une fois par heure au-dessus des fenêtres Windows ordinaires. La case Activation devient alors visible. Ouvrir ou fermer le dialogue ne désactive ni le contrôle GPU, ni le refroidissement, ni la surveillance, ni les actions sur les processus.

**Demande et réponse hors ligne de 20 caractères.** Ouvrez Activation, générez une demande pour l’appareil et enregistrez son code de 20 caractères dans un fichier TXT UTF-8. Le propriétaire utilise un générateur privé pour produire une réponse de 20 caractères liée à cette identité. Saisissez-la dans l’application : une réponse valide arrête les rappels. Un changement d’identité de l’ordinateur peut nécessiter une nouvelle réponse, sans recommencer la période initiale.

**État local et émetteur privé.** La demande est un code opaque dérivé de l’appareil ; le processus d’activation n’envoie pas le HWID sur Internet. Le générateur et le fichier de clé maître du propriétaire ne sont pas publiés. La vérification hors ligne compacte ne garantit pas une protection contre l’ingénierie inverse ou la modification de l’application. Les réglages sauvegardés, la régulation thermique et du refroidissement et l’inversion des champs System/Graphite sont conservés.

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.24-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.24-Installer.zip)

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
