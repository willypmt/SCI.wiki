# **1-Introduction**

Voici le wiki complémentaire pour le prototype n°3 version 1 du projet SCI (ancien SCAO), disponible au lien suivant :
https://raw.githubusercontent.com/AIREL46/SCAO

L'objectif est de concevoir et fabriquer par impression 3D le prototype au complet. Le détail de la partie mécanique est expliqué ci-dessous.

# **2-Objet de la mission**

* Appliquer les modifications 3D sur OpenSCAD
* Etudier le catalogue de la visserie 
* Vérifier que le système sont montable
* Etudier les dimensions du SHIELD 
* Créer la nomenclature avec détail
* Effectuer les impressions 3D dans un Fablab

# **3-Description de la mission**

Dans un premier temps, il faut s'équiper de matériels pour mesurer précisément (pied à coulisse numérique métrique et impérial, réglet, clés Allen, tournevis,...) ainsi que d'un multimètre et un oscilloscope pour la partie électronique, tous est disponible au Fablab Artilect. https://artilect.fr/ 

## Détail du design

Le nouveau design sur OpenSCAD est adapté au dimension du MKR WIFI (connecteur USB aligné avec l'écriture WIFI de la jupe). 
![Vue principale](https://github.com/willypmt/SCAO/blob/master/Images/Assemblage_f_wifi2.png)
La jupe est quasiment inchangée (suppression des bosses, ajout d'un trou).
![Jupe](https://github.com/willypmt/SCAO/blob/master/Images/jupe.png)
Le top et logo ont été légèrement agrandis de façon à se connecter au MKR WIFI. 
![Top+Logo](https://github.com/willypmt/SCAO/blob/master/Images/top.png)
La batterie est laissé à l'horizontal sur le shield, le système de maintien est constitué de deux sangles de serrage passant à travers deux fentes dans le SHIELD. 
![Vue principale](https://github.com/willypmt/SCAO/blob/master/Images/Assemblage_f_wifi.png)
Les entretoises rondes seront imprimées avec un diamètre extérieur de 4mm pour ne pas entrer en contact avec les connecteurs Arduino.
![Vue principale](https://github.com/willypmt/SCAO/blob/master/Images/Assemblage_f_wifi3.png)
![Vue principale](https://github.com/willypmt/SCAO/blob/master/Images/Assemblage_f_wifi4.png)

## Nomenclature

![Nomenclature](https://github.com/willypmt/SCAO/blob/master/Images/Nomenclature1.png)

|REP|Qty|Designation|Matière|Founisseur|Reference|
|---|---|---|---|---|---|
|I|1|Assemblage Wifi||||
|2|1|PCB||Achat||
|3|1|MKR1010||Achat||
|4|1|Batterie|LiPo|Conrad|1890528|
|5|3|Entretoise hexagonale M3x8|Acier zingué|Bricovis|ENTH03/008FFZN|
|6|1|Top|PLA|Fablab|top.slt|
|7|1|Logo|ABS|Fablab|Logo.stl|
|8|1|Jupe|PLA|Fablab|jupe_wifi.stl|
|9|4|Vis TC M2x30|Inox A2|Bricovis|TC02/030A2|
|10|4|Rondelle M2 ep=0.3|Nylon|Bricovis|RON02/005/0.3NYL|
|11|6|Rondelle M3 ep=0.5|Nylon|Bricovis|RON03.2/007/0.5NYL|
|12|1|Isolateur ep=2|ONYX|Blue Lab44|isolateur-433-v2.stl|
|13|2|Entretoise M3x5|Acier zingué|Bricovis|ENTH03/005FFZN|
|14|10|Vis à tête ronde fendue M3X6|Acier zingué|Bricovis|ENTH03/008FFZN|
|15|6|Entretoise mâle M3x5|Acier zingué|Bricovis|ENTH03/005MFZN|
|16|1|Entretoise de fixation ep=10|ALU|Olivier-Usinage|ent-fixation.dxf|
|17|2|thermomètre digital||Conrad|DS18B20|
|18|2|Vis sans Tête, Empreinte Hexagonale M4-4 (thermomètre digital+masse mécanique)|Acier zingué|Bricovis|STHCPLA03/006ZN|
|19|1|Connexion "masse mécanique"||Magasin||
|20|1|Couvercle|Inox|Achat||
|21|8|Entretoise Øint=2,2 Øext=4|PLA|FABLAB|Entretoise.stl|
|22|4|Ecrou M2|Inox A2|Bricovis|ECRHU02A2|
|23|2|Collier de serrage|Nylon|Bricovis|COLSER02.6/200NYLN|
|24|1|Câble micro USB| |Achat| |

## Fichiers créés ou modifiés 

Plans.dxf :
* MKR1010.dxf
* MKR1010-shield.dxf
* a3c.dxf (nouveau logo)

3D.scad : 
* Assemblage_f_wifi.scad
* dim1.scad
* entretoise.scad
* Equerre.scad
* jupe_wifi.scad
* Logo.scad
* MKR1010.scad
* MKR1010-shield.scad
* top.scad
* visserie.scad
* Cable T.scad
* Sangle.scad