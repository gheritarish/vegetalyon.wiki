<<<<<<< HEAD
## Introduction
Afin de pouvoir prendre en compte différents types de végétalisation de la ville possibles, nous avons travaillé sur la possibilité d'installer des toits végétalisés dans la zone étudiée. Pour cela, nous nous sommes appuyés sur le travail de mémoire de Barbara Tolino dont un résumé se trouve plus loin dans ce wiki. Ainsi, notre objectif était d'implanter ce même calculs de 4 indicateurs mais totalement avec des GeoDataFrame en Python, sans utiliser QGIS. Pour réaliser cette implémentation, nous nous sommes appuyés sur le module `t4gpd` développé par Thomas Leduc, un module dont l'objectif est de faciliter l'analyse spatiale en python, en complément de `GeoPandas`. 

Nous avons aussi utilisé les modules `Geopy` et `pysolar`. Le premier est utilisé afin de calculer des distances entre deux points situés à la surface de la terre et le deuxième afin de simuler les rayons du soleil qui atteignent un certain point sur Terre. 

## Traitements préalables 
On utilise la zone entière de notre projet, à savoir un buffer d'1km autour de l'Iris correspondant à la gare de Part-Dieu. Grâce à un fichier shapefile présent sur l'opendata du Grand Lyon, nous avons pu récupérer les toits plats sur cette zone. 

Par ailleurs, la législation - pour des raisons liées aux risques incendie - interdit de placer la structure permettant de végétaliser le toit trop proche du bord de ce toit. On applique donc un `buffer` qui permet de réduire les zones de 50cm sur les bords.
 
Ensuite, il est généralement recommandé d'installer un toit végétalisé sur des toits de surface suffisamment conséquente, c'est pourquoi on filtre les élements pour ne garder que ceux de plus de 50m2. 

## Efficacité thermique
Un premier indicateur qui permet de quantifier l'interet d'un toit végétalisé est l'efficacite thermique (ET). Cette efficacité est définie dans le mémoire de Barbara Tolino par l'économie d'énergie relative réalisée pour un bâtiment avec un toit végétalisé par rapport au même bâtiment sans toit végétal afin de présenter une même température de l'air dans le bâtiment. 


=======
## Introduction
Afin de pouvoir prendre en compte différents types de végétalisation de la ville possibles, nous avons travaillé sur la possibilité d'installer des toits végétalisés dans la zone étudiée. Pour cela, nous nous sommes appuyés sur le travail de mémoire de Barbara Tolino dont un résumé se trouve plus loin dans ce wiki. Ainsi, notre objectif était d'implanter ce même calculs de 4 indicateurs mais totalement avec des GeoDataFrame en Python, sans utiliser QGIS. Pour réaliser cette implémentation, nous nous sommes appuyés sur le module `t4gpd` développé par Thomas Leduc, un module dont l'objectif est de faciliter l'analyse spatiale en python, en complément de `GeoPandas`. 

Nous avons aussi utilisé les modules `Geopy` et `pysolar`. Le premier est utilisé afin de calculer des distances entre deux points situés à la surface de la terre et le deuxième afin de simuler les rayons du soleil qui atteignent un certain point sur Terre. 

## Traitements préalables 
On utilise la zone entière de notre projet, à savoir un buffer d'1km autour de l'Iris correspondant à la gare de Part-Dieu. Grâce à un fichier shapefile présent sur l'opendata du Grand Lyon, nous avons pu récupérer les toits plats sur cette zone. 

Par ailleurs, la législation - pour des raisons liées aux risques incendie - interdit de placer la structure permettant de végétaliser le toit trop proche du bord de ce toit. On applique donc un `buffer` qui permet de réduire les zones de 50cm sur les bords.
 
Ensuite, il est généralement recommandé d'installer un toit végétalisé sur des toits de surface suffisamment conséquente, c'est pourquoi on filtre les élements pour ne garder que ceux de plus de 50m2. 

## Efficacité thermique
Un premier indicateur qui permet de quantifier l'interet d'un toit végétalisé est l'efficacite thermique (**ET**). Cette efficacité est définie dans le mémoire de Barbara Tolino par l'économie d'énergie relative réalisée pour un bâtiment avec un toit végétalisé par rapport au même bâtiment sans toit végétal afin de présenter une même température de l'air dans le bâtiment. 

Cette efficacité thermique est liée au **RER** (Roof to Envelope Ratio) du bâtiment à savoir le rapport entre la surface du toit et la surface de son enveloppe (somme des surfaces de son toit et de ses façades laterales). 
On calcule donc ce **RER** en approximant que la surface des façades laterales est égale au périmètre multiplié par la hauteur totale du bâtiment. Cette aproximation ne permet pas de prendre compte des asymétries du bâtiment mais comme nous travaillons uniquement sur des toits plats nous pouvons supposer de manière raisonnable que ces bâtiments sont pour la majorité parallépidiques ou s'en rapprochent. 

Ensuite, nous réutilisons la formule d'efficacité thermique ainsi que la valeur des coefficients de cette équation présentée par Barbara Tolino dans son mémoire, elle-même s'appuyant sur les travaux de *Martens et al. (2008)*. Nous avons alors créé **ET**, notre coefficient d'efficacité thermique. Plus il est élevé, plus l'installation d'un toit végétalisé permettrait de réduire les besoins énergétiques du bâtiment. 

## Réduction de l'îlot de chaleur


>>>>>>> 1fc986aeb0ad73beecfe6c1de2a2d8334d9f254f
