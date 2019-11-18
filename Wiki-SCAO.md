# **1-Introduction**

Voici le wiki complémentaire pour le prototype n°3 version 1 du projet SCAO, disponible au lien suivant :
https://raw.githubusercontent.com/AIREL46/SCAO

L'objectif est de concevoir et fabriquer par impression 3D le prototype au complet. Le détail de la partie mécanique est expliqué ci-dessous.

# **2-Objet de la mission**

* Appliquer les modifications 3D sur OpenSCAD
* Etudier le catalogue de la visserie M2 et entretoises correspondantes
* Vérifier que le système sont montable
* Etudier les dimensions du SHIELD (en attente de la simulation du circuit imprimé)
* Mettre à jour la nomenclature détaillant chaque pièce
* Effectuer les impressions 3D dans un Fablab (PLA)

# **3-Description de la mission**

Dans un premier temps, il faut s'équiper de matériels pour mesurer précisément (pied à coulisse numérique métrique et impérial, réglet, clés Allen, tournevis,...) ainsi que d'un multimètre et un oscilloscope pour la partie électronique, tous est disponible au Fablab Artilect. https://artilect.fr/ 

## Détail du design

Le nouveau design sur OpenSCAD est adapté au dimension du MKR WIFI (connecteur USB aligné avec l'écriture WIFI de la jupe). 
![Vue principale](https://github.com/willypmt/SCAO/blob/master/Images/Assemblage_f_wifi2.png)
La jupe est quasiment inchangée (suppression des bosses, ajout d'un trou).
![Jupe](https://github.com/willypmt/SCAO/blob/master/Images/jupe.png)
Le top et logo ont été légèrement agrandis de façon à se connecter au MKR WIFI. 
![Top+Logo](https://github.com/willypmt/SCAO/blob/master/Images/top.png)
La batterie est maintenant positionnée à la verticale, il faut encore étudier le système de maintien (calage à travers une fente dans le SHIELD). 
![Vue principale](https://github.com/willypmt/SCAO/blob/master/Images/Assemblage_f_wifi.png)
Des rondelles isolantes (commerce ou fabrication) seront ajoutées entre le circuit imprimé et les entretoises.

## Nomenclature

|REP|Qty|Designation|Matière|Founisseur|Reference|
|---|---|---|---|---|---|
||1|Assemblage Wifi||||
|2|1|PCB||Achat||
|3|1|MKR1010||Achat||
|4|1|Batterie||Achat||
|5|3|Entretoise hexagonale M3X10|Inox|Bricovis||
|6|1|Top|PLA|Fablab|top.slt|
|7|1|Thermomètre digital||Conrad|DS18B20|
|8|1|Juppe|PLA|Fablab|jupe_wifi.stl|
|9|2|Entretoise M3X4.9-8-prof=4.6|Inox|Bricovis||
|10|1|Logo|ABS|Fablab|Logo.stl|
|11|4|Rondelle d=3 ep=0.5||Bricovis||
|12|1|Isolateur ep=2|ONYX|Blue Lab44|isolateur-433-v2.stl|
|13|2|Entretoise M3X4.9-8|Inox|Bricovis||
|14|8|Vis à tête ronde fendue M3X6|Inox|Bricovis||
|15|4|Entretoise M3X4.9-8-prof=4.6|Inox|Bricovis||
|16|1|Entretoise de fixation ep=10|ALU|Olivier-Usinage|ent-fixation.dxf|
|17|1|thermomètre digital||Conrad|DS18B20|
|18|1|Vis à tête hexagonale creuse M4 - 4 (thermomètre digital)||Bricovis|STHCPLA04/004NO|
|19|1|Connexion "masse mécanique"||Magasin||
|20|1|Vis à tête hexagonale creuse M4 - 4 (masse mécanique)||Bricovis|STHCPLA04/004NO|
|21|1|Couvercle|Inox|Achat||
|22|4|Entretoise M2X***-8|***|Achat||
|23|4|Entretoise M2X***-10|***|Achat||
|24|8|Vis M2x6|***|Achat||
|25|12|Rondelle M2|PLA|Fablab||