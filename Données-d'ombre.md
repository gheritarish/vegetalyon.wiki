## Introduction
L'un de nos objectifs a été de prendre en compte les données d'ombre dans la ville, afin de pouvoir établir quels endroits sont les plus pertinents pour planter des arbres. Notre étude avait pour objectif de pouvoir influencer les décisions de la ville. En effet, il nous semble plus intéressant de planter des arbres de grande taille aux endroits où la part d'ombre est la moins importante. L'été, cela permet ainsi de fournir de l'ombre aux passants.

## Critères choisis
Nous avons donc réalisé notre étude sur les critères suivants :
- la période de l'année, avec des calculs pour les équinoxes, les solstices, et à intervalles réguliers entre ces dates ;
- l'heure de la journée, avec des calculs à 10h, 13h et 16h, permettant le visualiser l'ombre présente lorsque le soleil se trouve à l'est, au zénith puis à l'ouest ;
- la température, en ajoutant des coefficients aux différentes dates de l'année, selon l'importance pour des passants de chercher de l'ombre ou non. En effet, il apparaît moins utile de chercher de l'ombre l'hiver lorsque les températures avoisinent le 0°C que l'été.

## Étude en python
Pour réaliser notre étude, nous nous sommes appuyés sur le module python `t4gpd` développé par Thomas Leduc, un module dont l'objectif est de faciliter l'analyse spatiale en python, en complément de `GeoPandas`.

Le module possède différentes fonctions pour l'étude des ombres, notamment les fonctions `STHardShadow` et `STTreeHardShadow` pour respectivement calculer l'ombre du bâti et l'ombre des arbres à une heure donnée.

Une fois ces différents calculs faits, en prenant en compte les coefficients, nous serons en mesure d'établir une carte avec des points plus ou moins au soleil au cours de l'année.

## Ouverture
A terme, cette étude peut mener à l'élaboration d'un indicateur de score d'ombre. Le principe serait d'augmenter le score d'un point à chaque fois qu'il se trouve à l'ombre. Ceci permettrait d'avoir une heatmap déterminant quels endroits sont les plus ensoleillés et lesquels ont moins besoin d'ajout d'espaces verts pour plus d'ombre. L'augmentation du score pourrait de plus être coefficientée selon le moment de l'année (un point gagnerait plus à être à l'ombre le midi en juillet plutôt qu'en plein hiver).