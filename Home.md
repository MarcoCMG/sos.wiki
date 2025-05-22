# Welcome to the sos wiki!



Guide : Intégrer un Capteur de Courant en Temps Réel pour un Bridage Précis

Pour un bridage de l'injection solaire en temps réel et ultra-précis, la méthode la plus efficace est d'utiliser un capteur de courant (un tore ou une pince ampèremétrique) placé sur l'arrivée générale de votre installation électrique. Ce capteur mesurera instantanément si vous consommez de l'électricité du réseau ou si vous en injectez, permettant à Home Assistant d'ajuster la production de vos micro-onduleurs en conséquence.

Ce guide couvrira :

Les prérequis (matériel).
L'automatisation Home Assistant pour le bridage.

1. Prérequis : Avoir un Capteur de Courant dans Home Assistant
Pour que cette méthode fonctionne, il est indispensable d'avoir un capteur de courant qui remonte sa mesure de puissance en temps réel dans Home Assistant. Cette mesure doit représenter la puissance totale qui transite par votre point de livraison (la connexion à Enedis).

Exemples de solutions matérielles compatibles avec Home Assistant :

Shelly EM / Shelly 3EM : Ce sont des compteurs d'énergie Wi-Fi qui utilisent des tores de courant. Le Shelly EM a 2 tores, le Shelly 3EM en a 3 (utile pour le triphasé). Ils s'intègrent nativement à Home Assistant et exposent des entités de puissance en temps réel (ex: sensor.shellyem_xxxx_channel_1_power).

IoTaWatt : Un système de surveillance d'énergie très précis et flexible, compatible avec Home Assistant via son intégration. Utilise plusieurs tores.
Emoncms / EmonPi : Une solution open-source de surveillance d'énergie qui peut collecter des données via des tores et les envoyer à Home Assistant.
Compteurs d'énergie avec sortie Téléinformation (TIC) ou impulsionnelle : Certains compteurs (Linky en mode Historique, ou anciens compteurs électromécaniques) peuvent être interfacés avec des modules comme le Zlinky_TIC (Zigbee) ou d'autres modules pour relever la consommation/production instantanée.

Ecojoko / Smappee / Emundo : Certains appareils plus "grand public" peuvent exposer leurs données à Home Assistant via des intégrations spécifiques, si disponibles.
Intégration d'onduleurs centraux : Si vous avez un onduleur central avec des tores intégrés (pour surveiller l'injection), son intégration Home Assistant pourrait déjà fournir cette donnée.

Vérification :
Assurez-vous que l'entité Home Assistant de votre capteur de courant mesure la puissance instantanée (en Watts) à l'arrivée générale, et qu'elle est mise à jour très fréquemment (idéalement toutes les 1 à 5 secondes). Cette entité sera le "cerveau" de votre automatisation.

Exemple d'entité : sensor.puissance_reseau_instantannee ou sensor.shelly_em_total_power

2. Automatisation Home Assistant pour le Bridage en Temps Réel
Une fois que vous avez votre capteur de courant, vous pouvez adapter l'automatisation suivante. Cette automatisation va lire la puissance mesurée par votre tore, et ajuster la puissance de vos micro-onduleurs (Deye, HMS, etc.) pour tenter de maintenir un équilibre (zéro injection).

Principes de l'automatisation :

Déclenchement rapide : L'automatisation est déclenchée très fréquemment (ici, toutes les 15 secondes) pour réagir aux changements de consommation/production. Vous pouvez expérimenter avec des intervalles plus courts (5-10 secondes) si votre Home Assistant et vos micro-onduleurs sont réactifs.

Lecture de la puissance réseau : On utilise l'entité du capteur de courant (sensor.votre_capteur_puissance_reseau) pour savoir si l'on injecte (valeur négative, ex: -100W) ou si l'on consomme du réseau (valeur positive, ex: +200W).

Ajustement des consignes : La puissance de sortie de chaque onduleur est ajustée en fonction de la puissance réseau, en essayant de "ramener" la puissance réseau vers 0W.

Si injection (valeur négative) : Réduire la production des onduleurs.

Si consommation (valeur positive) : Augmenter la production des onduleurs (jusqu'à leur maximum, ou jusqu'à ce que la batterie soit pleine).
Facteurs de correction : Les facteur_deye et facteur_hms permettent d'ajuster la "sensibilité" de l'ajustement. Vous devrez peut-être les expérimenter pour trouver les valeurs optimales qui évitent les "oscillations" (trop d'injection, puis trop de tirage, etc.).

Limitation : Les consignes sont toujours limitées entre 0% et 100% de la puissance nominale de l'onduleur.

Gestion de batterie (optionnel) : L'exemple inclut une logique pour pousser la production à 100% si la batterie n'est pas pleine, pour maximiser la charge avant de brider.

.........................................................................................................
action:
  - variables:
      # Puissance réseau (fournie par un capteur comme un tore ou autre)
      puissance_reseau: >
        {{ states("sensor.yourenergyprobe") | float(0) }}   _ici # <<<<<<<< REMPLACER sensor.yourenergyprobe par votre sensor! >>>>>>>>
