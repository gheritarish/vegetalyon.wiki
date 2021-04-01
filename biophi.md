## Introduction
L'objectif de cet indicateur est de prendre un compte la place des arbres dans la ville, en tant qu'habitant se déplaçant à pied ou d'autres mobilités douces. En effet, bien que la végétalisation ai beaucoup de qualités purement pratiques, elle est aussi mise en avant pour l'athmosphère que la proximité des arbres procure sur les citoyen, à un niveau plus sensible. Ainsi, en se basant sur les isovistes, c'est à dire les champs de visions depuis les parcours urbains, nous pouvons identifier les zone les moins vertes au sens le plus littéral du terme. 

## Critères choisis
Afin de limiter l'étude à des temps de calculs abordable et sans les connaissance des outils mathématique de distance pondéré précis nous avons décidé de bâtir notre indicateur selon les critères suivants: 
-le champ de vision pris en compte serait de 50m
-la distance n'est pas prise en compte, seul le nombre d'arbre dans la zone de vision
-la direction de la voirie n'est pas prise en compte
-les points capteurs sont répartis tous les 10 metres le long des voiries

## Données utilisées
Les données utilisées pour cet indicateurs sont les suivantes:
BD topo:
- Bâtiments : Polygones géoréférencés
- Voiries : Lignes géoréférencées
Donnée complémentaires:
- Arbres d'alignement de la ville de Lyon : Points géoréférencés

## Fonctionnement de l'algorythme
Le fonctionnement de cet indicateur est le suivant
* Récupération des données nécessaires. Les calculs étant volumineux, se restreindre sur une petite zone pour un ordinateur classique.
* Définir nos points capteurs le long des axes de voirie
* Calculer les aires d'isovist à 50 metres pour chaque capteur
* Associer à chaque capteur le nombre d'arbres recensé dans la zone
* En déduire un indicateur basé sur la médiane: k = Nombre d'arbres / (Médiane * 2)
* Afficher la carte de l'aire considérée avec des points de couleur pertinents
* Une fois le calcul terminé, nous exportons le résultat dans un fichier shapefile, pour pouvoir l'ouvrir dans QGIS


## Étude en python
En complément des bibliothèques classiques telles que Geopandas, Shapely, Mathplotlib etc., nous avons utilisés la bibliothèque Python T4gpd développée par Mr.Thomas Leduc, pour les deux fonctions que voici:

*Utilisation de `STDensifier`* : 
Cette fonction permet de créer des capteur, ou point d'intérêt, le long d'une géométrie, ici la couche voirie. 

*Utilisation de `STIsovistField2D`* : 
ette fonction permet d'extraire autour d'un point, une aire correspondant à tous les points dans un certain rayon qui ne sont pas occultés par

## Mise en place de la méthode
* Récupération des données nécessaires : Données des bâtiments, des arbres. Les calculs étant volumineux, se restreindre sur une petite zone pour un ordinateur classique.

* Une fois le calcul terminé, nous exportons le résultat dans un fichier shapefile, pour pouvoir l'ouvrir dans QGIS et classer selon le coefficient d'ombre.

## Limites de cette méthode
