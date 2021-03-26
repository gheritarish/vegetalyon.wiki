## Introduction


## Critères choisis

## Étude en python


*Utilisation de `STHardShadow`* : 

*Utilisation de `STTreeHardShadow`* : 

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
