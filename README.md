# Système de cartographie 3D d'intérieur par SLAM avec Point-LIO et le LiDAR 4D Unitree L2
Ce projet est réalisé dans le cadre de mon projet de fin d'études en ingénierie. Il vise à associer des outils et des technologies innovants, aussi bien logiciels (Point-LIO, ROS 2) que matériels (LiDAR 4D Unitree L2, Jetson Xavier NX), tout en les adaptant à l'environnement de travail et aux conditions réelles d'utilisation.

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
<img width="331" height="331" alt="Image1" src="https://github.com/user-attachments/assets/16c9f290-156f-482f-90f6-53f857a34747" />

# Capteur : LiDAR 4D Unitree L2
<img width="2400" height="1792" alt="lidar L2" src="https://github.com/user-attachments/assets/4757ac7d-fcbe-402e-b40e-da5497b8afb0" />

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

# Pistes d'évolution
- Intégrer la carte produite dans une chaîne complète de navigation autonome sous ROS 2.
- Évaluer l'utilisation de la vitesse Doppler du LiDAR L2 pour détecter les obstacles dynamiques.
- Ajouter des mesures quantitatives reproductibles de précision, de dérive et de performance.


