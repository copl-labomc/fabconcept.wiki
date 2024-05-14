Ce document permet d'identifier les composants nécessaires à la conception d’une tour à fibre plastique. Il y aura ensuite une section dédiée au magasinage des pièces pour la conception de la machine. For usage instructions, see the Equipment table in the Inventaire base on Airtable.

# **Alimentation de la préforme:**

Cette section comporte toutes les parties qui servent à insérer la préforme dans le fourneau.

### Système de centralisation de la préforme:
Ce système doit permettre de centrer la préface dans le four pour que celle-ci soit uniformément chauffée. Ce système doit être robuste et le plus précis possible. Il doit aussi être en mesure de tenir la préforme suffisamment solide pour que celle-ci ne glisse pas durant l’étirage de la fibre.

### Moteurs:
Les deux moteurs sont couplés à une “lead screw” qui permet de déplacer la plateforme du système de centralisation du haut vers le bas pour insérer la préforme dans le fourneau. Ce système doit être assez puissant et rigide pour que la force appliquée sur le tirage de la fibre n’impacte pas le rythme d’alimentation de la préforme.

### Système de guidage:
Comme un seul moteur n’est pas suffisant pour que l’alimentation de la préforme soit stable il faut que celui-ci soit couplé à un système de guidage. Encore une fois, ce système doit être le plus robuste possible pour que l’alimentation soit stable.
(Schémas)

# Servo du système:

### Arduino:
Pour contrôler le back war du système on utilise un arduino qui va contrôler l’alimentation de la préforme avec une library qui comporte la vitesse de d’insertion de la préforme dans le fourneau selon certaine caractéristique de de la préforme.

### Arduino UNO Rev3 board:
Ce “Shield” sert a donner au Arduino la capacité de contrôler plusieurs moteurs à la fois ainsi que d’implémenter un asservissement PID. Il produit en sortie une basse tension ce qui est parfait pour alimenter les trois moteurs de la tour a fibre.

# Étirage de la fibre:

### Outil de mesure:
De petite modification au niveau de la composition de la préforme, du débit de gaz interne la  fibre ou encore au niveau de plusieurs entreprises proposent des jauges de diamètre pour les tours d'étirage de fibres qui utilisent des lasers pour des mesures précises, atteignant une précision de l'ordre de quelques centaines de micromètres. Cet outil doit être monté sur une structure stable pour que la mesure de la fibre soit exacte.

### Thermomètre:
Pour s’assurer un étirage constant et que la fournaise produise toujours la même chaleur, l’utilisation d’un thermomètre est donc utile durant l’étirage de la fibre.

### Moteur + tensiomètre:
Pour l’étirage de la fibre, le moteur doit pouvoir transmettre la tension de la fibre à l'Arduino. Pour ce faire, il va falloir utiliser un moteur qui comporte un tensiomètre intégrer. Le moteur n’a pas besoin de tourner a de grande vitesse mais seulement d’avoir un torque assez puissant.
(Schémas)


# Matériel à acheter:

### Mesure du diamètre:
Keyence Complete package (Single-axis) IG-010 communicateur + IG-1000 tête de mesure modulaire (Ce modèle est un modèle temporaire qui sera amélioré pour le système plus précis qui suit)
Keyence Complete package (Dual-axis) LS-9006D tête de mesure à deux axes avec une technologie LED + LS-9501P communicateur + CB-B3 cable

### Arduino UNO:
https://store.arduino.cc/usa/arduino-uno-rev3
Arduino UNO Rev3 board:
https://www.adafruit.com/product/1438

## Matériel à produire:

### Structure de la tour:
Pied de soutien: Le pied de soutien est une grande plaque avec un ancrage pour insérer des breadboard optique. Il va falloir poser un contre poid (Le "backboard" bread optique joue le rôle de poid) pour s’assurer que la structure de la tour soit stable. L’ajout rail optique pour le soutien et pour ajout de matériel de mesure serait intéressant.


