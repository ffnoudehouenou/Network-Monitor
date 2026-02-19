Moniteur Réseau
Une application de surveillance réseau en temps réel ultra-performante conçue pour les ingénieurs réseau. Elle suit la connectivité, la latence, la perte de paquets, le jitter, les vitesses réseau, et fournit des diagnostics avancés avec des mises à jour instantanées.
Fonctionnalités

Surveillance ultra-réactive : Vérifie la connectivité réseau toutes les secondes.
Métriques avancées :
Latence, perte de paquets, jitter, vitesses de téléchargement/upload.
Localisation du serveur de test de vitesse et informations sur le FAI.


Détection instantanée : Affiche les déconnexions/reconnexions immédiatement avec alertes visuelles et sonores.
Historique intelligent : Stocke jusqu'à 50 événements significatifs, réduisant les entrées redondantes.
Interface responsive :
Interface moderne en français avec WebSocket pour des mises à jour en temps réel.
Vue avancée pour les métriques techniques (jitter, perte de paquets, etc.).
Graphique des tendances (latence, jitter, vitesses) avec Chart.js.
Tableau historique triable avec colonne de temps de déconnexion.


Diagnostics avancés : Recommandations basées sur les métriques avec niveaux de sévérité (Critical, Warning, Info).
Performance optimisée : Tests de vitesse asynchrones, gestion efficace de l'historique, et throttling WebSocket.

Comment ça fonctionne
Surveillance serveur

Backend Python ping le DNS de Google (8.8.8.8) toutes les secondes.
Mesure la latence, la perte de paquets, le jitter, et effectue des tests de vitesse toutes les 10 minutes.
Enregistre les événements critiques dans networkinfo.log et met à jour l'historique uniquement sur changements significatifs.

Détection client

Interface JavaScript utilise WebSocket pour des mises à jour instantanées.
Détecte les événements de connexion/déconnexion du navigateur.
Affiche des graphiques de tendances et un tableau historique triable.

Installation
Avec Docker (Recommandé)

Assurez-vous d'avoir Docker installé.
Clonez ce dépôt :git clone <repository-url>
cd network-monitor


Construisez l'image Docker :docker build -t network-monitor .


Lancez le conteneur :docker run -p 5000:5000 network-monitor


Ouvrez votre navigateur à http://localhost:5000.

Installation manuelle

Assurez-vous d'avoir Python 3.11+ installé.
Clonez ce dépôt :git clone <repository-url>
cd network-monitor


Installez les dépendances :pip install -r requirements.txt


Lancez l'application :python app.py


Ouvrez votre navigateur à http://localhost:5000.

Améliorations clés

Nouvelles métriques : Perte de paquets, jitter, localisation du serveur, et FAI pour une analyse approfondie.
Colonne de déconnexion : Ajout d'une colonne dans l'historique pour afficher les temps de déconnexion.
Performance :
Tests de vitesse asynchrones pour éviter les blocages.
Historique limité aux changements significatifs.
Logging réduit aux événements critiques.


Interface utilisateur :
Vue avancée pour les métriques techniques.
Graphique interactif des tendances.
Tableau triable et tooltips explicatifs.


Diagnostics : Conseils précis avec niveaux de sévérité pour une résolution rapide des problèmes.

Dépendances
Voir requirements.txt pour la liste complète des dépendances. Principales dépendances :

Flask 2.3.3
Flask-SocketIO 5.3.6
speedtest-cli 2.1.3

Captures d'écran
(À ajouter si nécessaire)
