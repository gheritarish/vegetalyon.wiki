## Introduction
Parmi les différents indicateurs à produire, le premier auquel nous avons pensé est la proximité aux arbres en chaque point. En effet pour planter de nouveaux arbres, il est intéressant de connaitre les zones les moins arborés ainsi que celles qui ont déjà une concentration d'arbre importante.

Nous avons donc décidé de créer un indicateur qui considère en chaque point la proximité aux arbres et qui répond à plusieurs critères. En effet d'une part l'indicateur doit prendre en compte la présence d'arbre dans la zone en général mais aussi favorisé les petits ilots d'arbres qui créent des petits ilots de fraicheur. L'indicateur s'apparente alors à une heatmap de le concentration d'arbres.

Pour développer un tel indice nous avons récupérer les données de bâtiments et d'arbres de la ville de Lyon. Voici le raisonnement pour créer l'indicateur : 
```
Créer un maillage de l'espace.
Pour chaque maille, calculer le nombre d'arbre qui se trouve à proximité.
Attribuer un score de proximité entre 0 et 1 à cette maille.
```

## Critères choisis
Le critère principale de cette étude est **la proximité aux arbres**. Il y a ensuite à décider de deux paramètres important : quelle est la distance maximale qu'on peut encore appeler "proximité" et à quelle point les ilots d'arbres regroupés influencent sur la concentration.
Ces valeurs ont été choisi arbitrairement dans le code (la proximité est un rayon de 100m) mais les paramètres sont ostensibles et peuvent être facilement modifier selon le besoin.

## Étude en python
Pour réaliser notre étude, nous nous sommes appuyés sur le module python [`t4gpd`](https://sourcesup.renater.fr/projects/t4gs/) développé par Thomas Leduc, un module dont l'objectif est de faciliter l'analyse spatiale en python, en complément de `GeoPandas`.

Le module possède une fonction très intéressante et utile `STGrid` qui permet de créer des sensors (maillage) autour des batiments.

*Utilisation de `STGrid`* 

## Mise en place de la méthode
* Récupération des données nécessaires : Données des bâtiments, des arbres, des routes, des parcs et jardins.

## Discussion sur cette méthode
Cette méthode n'est pas parfaite et ne peut pas l'être
