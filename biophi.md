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

##Fonctionnement de l'algorythme
Le fonctionnement de cet indicateur est le suivant
-Définir nos points capteurs le long des axes de voirie
-Calculer les aires d'isovist à 50 metres pour chaque capteur
-Associer à chaque capteur le nombre d'arbres recensé dans la zone
-En déduire un indicateur basé sur la médiane
-Afficher la carte de l'aire considérée avec des points de couleur pertinents

## Étude en python
En complément des biliothèques classiques telles que Geopandas, Shapely, Mathplotlib etc., nous avons utilisés la biliothèque Python T4gpd développée par Mr.Thomas Leduc, pour les deux fonctions que voici:

*Utilisation de `STDensifier`* : 
Cette fonction permet de créer des capteur, ou point d'intérêt, le long d'une géométrie, ici la couche voirie. 

*Utilisation de `STIsovistField2D`* : 

## Mise en place de la méthode
* Récupération des données nécessaires : Données des bâtiments, des arbres. Les calculs étant volumineux, se restreindre sur une petite zone pour un ordinateur classique.
* Via QGis, et en utilisant le plugin MMQGis, création d'une grid de points 5x5 (en m). Bien veiller à ce que la grille se retrouve aux mêmes coordonnées que le reste des données.
* En `python`, nous importons les différentes couches pour le calcul d'ombres : la couche des bâtiments (`Buildings.shp`), la couche des routes (`voiries_mask.shp`), la couche des parcs et jardins (`com_parc_jardins_mask.shp`) et la couche des arbres présents dans la rue (`Arbres_alignement.shp`).
* Une fois ces couches importées, nous importons la grille dans un nouveau geodataframe, et en lui appliquant la fonction `Grid.py` on réduit la grille en supprimant les points qui se trouvent dans les bâtiments, dans les parcs et jardins (que l'on suppose suffisamment végétalisés) et sur la chaussée. Ceci permet de réduire les temps de calcul.
* Nous ne gardons pour notre calcul que les bâtiments ayant une hauteur positive et les arbres ayant un feuillage de taille positive (pour éviter les problèmes lors du calcul d'ombres).
* Pour chaque moment choisi, nous ajoutons deux colonnes dans le geodataframe de la grille : l'une indiquant 1 si le point est à l'ombre d'un bâtiment, 0 sinon ; l'autre indiquant 1 si le point est à l'ombre d'un arbre, 0 sinon.
* À partir de ces deux colonnes, nous mettons à jour le coefficient d'arbre : 
  * si l'un des deux coefficients est à 1, alors le coefficient d'ombre est inchangé, puisque le point est à l'ombre d'un arbre ou d'un bâtiment;
  * si les deux coefficients sont à 0, alors le coefficient d'ombre augmente de *x*.
* *x* est donné selon les critères suivants : 
  * de mai à août le midi, *x = 10*
  * de mai à août à 10h et 16h, *x = 7*
  * en mars, avril, septembre et octobre à midi, *x = 5*
  * en mars, avril, septembre et octobre à 10h et 16h, *x = 3*
  * en janvier, février, novembre et décembre, quelle que soit l'heure, *x = 1*
* Une fois le calcul terminé, nous exportons le résultat dans un fichier shapefile, pour pouvoir l'ouvrir dans QGIS et classer selon le coefficient d'ombre.

## Limites de cette méthode
