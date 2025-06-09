Bienvenue sur le wiki officiel de TFE_automation_compliance_CIS !

Ce projet est réalisé dans le cadre de mon Travail de fin d'étude pour mes 3 années en Technologies de l'Informatique à L'EPHEC. Le but est de créer un outil modulable permettant de générer des rapports de conformité par rapport aux bonnes pratiques CIS. Pour l'instant les fonctionnalités de l'outil sont seulement disponibles pour les fabricants Cisco.

Voici les différentes fonctionnalités implémentées: 

* Détecter la technologie de l'appareil utilisée.
* Se connecter en SSH sur un appareil pour y récupérer les fichiers de configurations.
* Générer un rapport de conformité par rapport aux bonne pratiques CIS.
* Séléctionner les commandes à appliquer sur base du rapport.
* Appliquer toutes les commandes sur base du rapport. 

## Représentation des modules et de l'architecture

Voici un schéma pour mieux illustrer l'architecture du projet et les différents modules qui intéragissent entre-eux.


![schéma de l'architecture](https://github.com/user-attachments/assets/31f22b0f-9f0c-44b9-ac16-207eb932309e)
