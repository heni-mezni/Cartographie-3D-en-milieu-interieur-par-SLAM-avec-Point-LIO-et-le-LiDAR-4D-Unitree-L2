# Système de cartographie 3D d'intérieur par SLAM avec Point-LIO et le LiDAR 4D Unitree L2
Ce projet est réalisé dans le cadre de mon projet de fin d'études en ingénierie. Il vise à associer des outils et des technologies innovants, aussi bien logiciels (Point-LIO, ROS 2) que matériels (LiDAR 4D Unitree L2, Jetson Xavier NX), tout en les adaptant à l'environnement de travail et aux conditions réelles d'utilisation.

## Remerciements
Ce projet est basé sur l'implémentation ROS2 originale de Point-LIO par Daniel Florea : https://github.com/dfloreaa/point_lio_ros2. J'ai travaillé à partir du code de ce dépôt et y ai apporté quelques modifications, principalement sur les paramètres de configuration de Point-LIO afin de les adapter à mon projet.

> **Remarque :** Certains diagrammes sont conservés en anglais, étant donné que le projet est développé dans cette langue et que la terminologie technique utilisée est issue de supports et de documentations anglophones. Les mots-clés techniques sont ainsi maintenus dans leur formulation originale afin de préserver leur précision et leur cohérence.

# Apports du travail
- Intégration du LiDAR Unitree L2 et de son IMU à un environnement ROS 2.
- Mise en service du pilote LiDAR sur NVIDIA Jetson Xavier NX et vérification des nuages de points dans RViz2.
- Intégration de Point-LIO et réglage itératif de ses paramètres pour adapter l'estimation aux caractéristiques du capteur et de son montage.
- Diagnostic de problèmes concrets : dérive à l'arrêt, horodatage, orientation des repères, instabilité lors des rotations et perte de détails dans les surfaces.
- Validation sur une trajectoire en boucle dans un environnement intérieur, avec retour proche de la position de départ et export d'une carte PCD.

# Environnement logiciel et matériel
- **Robot :** plateforme mobile agricole
- **Capteur :** Unitree 4D LiDAR L2 avec IMU intégrée
- **Calcul embarqué :** NVIDIA Jetson Xavier NX, 16 Go
- **Système :** Ubuntu 22.04 LTS
- **Middleware :** ROS 2 Humble
- **Algorithme :** Point-LIO (implémentation ROS 2)
- **Outils :** RViz2 pour la visualisation, rosbag2 pour l'enregistrement et la relecture
- **Format de carte :** PCD (nuage de points)

# Plateforme matérielle: Robot mobile terrestre
<img width="543" height="724" alt="robot" src="https://github.com/user-attachments/assets/7b0307c6-f64c-4c87-869b-db1adf00177d" />

# Capteur : LiDAR 4D Unitree L2
<img width="600" height="448" alt="lidar L2" src="https://github.com/user-attachments/assets/4757ac7d-fcbe-402e-b40e-da5497b8afb0" />

# Architecture du système
Le système est réparti en deux unités qui communiquent via un réseau sans fil local :
- Côté robot (Jetson Xavier NX) : exécute le pilote du Unitree L2 et publie les nuages de points et les données IMU sur ROS 2. Le Jetson est configuré en point d'accès, et le PC y accède par SSH.
- Côté PC (Ubuntu 22.04) : reçoit les données, exécute Point-LIO, visualise l'ensemble dans RViz2 et sauvegarde la carte obtenue.

# Déroulement du projet
1. Étude de l'état de l'art en SLAM 3D et sélection de Point-LIO.
2. Préparation de l'environnement logiciel et choix des outils.
3. Configuration du Jetson et validation du pilote LiDAR dans RViz2.
4. Intégration de Point-LIO, calibration des repères et réglage des paramètres.
5. Validation de la cartographie sur un parcours intérieur et export de la carte PCD.

# Pourquoi Point-LIO ?
Point-LIO se distingue des approches LiDAR-IMU classiques par quatre choix d'architecture.

## Cadre LIO point par point:
- Point-LIO élimine les distorsions dues au mouvement dans les systèmes LiDAR classiques en traitant chaque point individuellement selon son horodatage précis, permettant ainsi une estimation d'état beaucoup plus rapide, de 4 à 8 kHz.
<img width="1280" height="720" alt="Diapositive1" src="https://github.com/user-attachments/assets/d808511d-a549-425d-ba34-ec98629120ec" />

- Le théorème de Nyquist-Shannon établit qu'un système doit échantillonner un signal à une fréquence au moins deux fois supérieure à celle de ses variations pour éviter le phénomène de repliement spectral (aliasing) et garantir une estimation fidèle du mouvement.
<img width="1280" height="720" alt="Diapositive2" src="https://github.com/user-attachments/assets/33f33226-68b3-4754-b090-0e0ee77b2272" />

- Point-LIO repose sur trois processus d’échantillonnage complémentaires : l’IMU à 200 Hz, le LiDAR à 230 000 Hz et l’odométrie à 4 000–8 000 Hz, cette dernière fréquence résultant du traitement individuel de chaque point LiDAR.
<img width="1280" height="720" alt="Diapositive3" src="https://github.com/user-attachments/assets/5e1124a2-23bd-40cf-9b4b-66ee57475709" />

- Point-LIO se distingue des systèmes classiques par un taux de mise à jour élevé (4–8 kHz) et une bande passante supérieure à 150 Hz, permettant de suivre fidèlement les mouvements rapides grâce au traitement individuel des points LiDAR, contrairement à FAST-LIO2 dont les performances sont limitées par la fréquence d'acquisition des images.
<img width="1280" height="720" alt="Diapositive4" src="https://github.com/user-attachments/assets/5dacf5ed-940c-41a9-a710-439ec01b9ade" />

## Modèle stochastique augmenté:
- Les systèmes LIO classiques à couplage étroit, tels que FAST-LIO2, utilisent les mesures de l’IMU (vitesse angulaire et accélération linéaire) pour prédire l’état du système, en supposant leur validité permanente. Cependant, lorsque les limites de mesure du capteur sont dépassées (saturation), les valeurs deviennent erronées, entraînant une accumulation rapide des erreurs et une divergence de l’estimation de l’état.
<img width="1280" height="720" alt="Diapositive a1" src="https://github.com/user-attachments/assets/8785a02d-c0b2-49ba-a978-cefee3145275" />

- Point-LIO surmonte cette limitation en intégrant la vitesse angulaire et l’accélération linéaire de l’IMU directement dans le vecteur d’état du filtre de Kalman, afin de les estimer de manière probabiliste plutôt que de les considérer comme des entrées connues. Cette approche repose sur des intégrateurs stochastiques et une estimation probabiliste, permettant d'affiner continuellement les états inertiels à partir des mesures de l’IMU et du LiDAR.
<img width="1280" height="720" alt="Diapositive a2" src="https://github.com/user-attachments/assets/b886ce77-dac2-4ade-85f7-ab44a784202b" />

## Nouvelle architecture d’odométrie LiDAR : approche point-vers-carte (Point-to-Map):
- L’évolution de l’odométrie LiDAR repose sur l’amélioration progressive de la précision géométrique et de la fréquence d’estimation de l’état, jusqu’à l’approche Point-to-Map de Point-LIO, qui élimine le compromis entre ces deux performances.
<img width="1280" height="720" alt="Diapositive b1" src="https://github.com/user-attachments/assets/b18b3abf-75b4-4248-a231-729bb9ac5497" />

## Système entièrement couplé:
- La fusion des données IMU-LiDAR comprend plusieurs approches : les systèmes faiblement couplés traitent les capteurs indépendamment, tandis que les systèmes fortement couplés les intègrent dans un estimateur commun. Point-LIO propose une variante améliorée du couplage étroit, en considérant les mesures IMU comme des observations plutôt que des entrées du modèle, ce qui lui permet de résister à la saturation des capteurs tout en assurant une estimation en temps réel.
<img width="1280" height="720" alt="Diapositive c1" src="https://github.com/user-attachments/assets/0fa58b97-58c8-43c4-92be-e7d744e1ee11" />

# Résultats
Après l'ensemble du processus de réglage, le système a démontré :
- Une odométrie correcte, stable et sans dérive.
- Une estimation précise de la pose initiale.
- Un comportement fluide et robuste lors de rotations rapides et brusques.
- Des nuages de points nets et bien définis, avec une détection correcte des plans.
- Un retour fiable à la position initiale, même sur des trajectoires difficiles.
Résultat final de cartographie dans un environnement réel.
<img width="1850" height="1053" alt="final test" src="https://github.com/user-attachments/assets/ad559c4e-2706-4681-ac6e-5b704d6f2850" />

Carte 3D finale du nuage de points de l’environnement de test, chargée à partir d’un fichier PCD.
<img width="1850" height="1053" alt="final test pcd" src="https://github.com/user-attachments/assets/a37ace72-4e1d-44c8-b7fe-2c887f29923c" />

# Pistes d'évolution
- Intégrer la carte produite dans une chaîne complète de navigation autonome sous ROS 2.
- Évaluer l'utilisation de la vitesse Doppler du LiDAR L2 pour détecter les obstacles dynamiques.
- Ajouter des mesures quantitatives reproductibles de précision, de dérive et de performance.

# Références
- He, D., Xu, W., Chen, N., Kong, F., Yuan, C., & Zhang, F. (2023). *Point-LIO: Robust High-Bandwidth Light Detection and Ranging Inertial Odometry*. Advanced Intelligent Systems, 5(7), 2200459.
- [Implémentation ROS 2 de Point-LIO](https://github.com/dfloreaa/point_lio_ros2)
- [Unitree Unilidar SDK 2](https://github.com/unitreerobotics/unilidar_sdk2)
- [LiDAR 4D Unitree L2](https://www.unitree.com/L2)
- [NVIDIA Jetson Xavier NX](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-xavier-nx/)
- [Documentation ROS 2 Humble](https://docs.ros.org/en/humble/index.html)


