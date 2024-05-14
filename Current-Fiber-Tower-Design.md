Ce document permet d'identifier les composants nécessaires à la conception d’une tour à fibre plastique. Il y aura ensuite une section dédiée au magasinage des pièces pour la conception de la machine. For usage instructions, see the Equipment table in the Inventaire base on Airtable.

# **Alimentation de la préforme:**

Cette section comporte toutes les parties qui servent à insérer la préforme dans le fourneau.

### Système de centralisation de la préforme:
Ce système doit permettre de centrer la préface dans le four pour que celle-ci soit uniformément chauffée. Ce système doit être robuste et le plus précis possible. Il doit aussi être en mesure de tenir la préforme suffisamment solide pour que celle-ci ne glisse pas durant l’étirage de la fibre.

### Moteur:
Un moteur est couplés à une “lead screw” qui permet de déplacer la plateforme du système de centralisation du haut vers le bas pour insérer la préforme dans le fourneau. Ce système doit être assez puissant et rigide pour que la force appliquée sur le tirage de la fibre n’impacte pas le rythme d’alimentation de la préforme. La préforme est guidée tranquillement dans le fourneau.

### Fourneau

Le fourneau est alimenté par un contrôleur de température Omron G3PW. Celui-ci garde la température constante à 280&deg; C. Cette partie est indépendante du reste du système et est activé en branchant le fil électrique étiqueté (Je m'en rappelle plus) dans une prise de courant. 

# Étirage de la fibre:

## Outils de mesure:

De petites modifications au niveau de la composition de la préforme, du débit de gaz, etc. modifient le diamètre de la fibre lorsqu'elle est étirée. Il faut donc continuellement vérifier l'état de la fibre avec différents outils de mesure. 

### Mesure du diamètre:
Le diamètre de la fibre doit continuellement être mesuré afin d'ajuster la vitesse à laquelle elle est étirée. Cette mesure est effectuée à l'aide du capteur laser IG-010 de Keyence. 

### Thermomètre:
Le contrôleur de température s'occupe de mesurer la température avec un thermocouple et de la garder constante.

### Cabestan:
Un deuxième moteur fait tourner deux roues. Cette partie, appelée cabestan, étire la fibre à vitesse constante lorsque celle-ci est coincée entre les deux roues. Pour le moment, le moteur est trop lent et l'étirage se fait à la main.

### Bobine
Une bobine pour enrouler la fibre nouvellement étirée est située en dessous du cabestan. Elle doit être tournée à la main, mais elle devrait être motorisée dans un avenir proche.

# Contrôle du système:

### M415B Stepper Motor Driver 
Les moteurs sont actionnés avec des modules M415B. Ils sont présentement configurés à un courant maximal de 0,42A et aucun microstepping.

### Source d'alimentation
L'alimentation des moteurs et du capteur est fournie par la source CA-U4 de Keyence. Cette source a une sortie de 24V et un courant maximal de 6,5A.


### Arduino:
Les moteurs sont contrôlés par un Arduino UNO. Le moteur de la préforme est connecté aux pins 4 et 5 tandis que le moteur du cabestan est connecté aux pins 2 et 3. Deux potentiomètres, reliés aux pins A0 et A1 servent à modifier la vitesse des moteurs. Le capteur laser est quant a lui branché à la pin A2. On utilise la librairie AccelStepper pour le contrôle des moteurs.

### GUI (General User Interface)
L'Arduino est branché à un ordinateur portable qui affiche l'interface graphique de contrôle. L'ordinateur communique avec le module Arduino par communication Serial. Il reçoit la vitesse des deux moteurs ainsi que le diamètre mesuré par le capteur laser. Sur l'interface, des boutons pour partir et arrêter les moteurs sont présents. La vitesse des deux moteurs est aussi affichée.

### Diagramme fonctionnel

![Diagramme fonctionnel](https://github.com/copl-labomc/fabconcept/assets/151687285/71866a91-7a97-4be3-82f0-f7d5a1e8f4a5)




# Idées pas encore implémentées
- Tensiomètre pour mesurer la tension de la fibre
- Contrepoids de soutien pour la stabilité de la tour

### Structure de la tour (Whatever that means):
Pied de soutien: Le pied de soutien est une grande plaque avec un ancrage pour insérer des breadboard optique. Il va falloir poser un contre poid (Le "backboard" bread optique joue le rôle de poid) pour s’assurer que la structure de la tour soit stable. L’ajout rail optique pour le soutien et pour ajout de matériel de mesure serait intéressant.
