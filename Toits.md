## Introduction
Afin de pouvoir prendre en compte différents types de végétalisation de la ville possibles, nous avons travaillé sur la possibilité d'installer des toits végétalisés dans la zone étudiée. Pour cela, nous nous sommes appuyés sur le travail de mémoire de Barbara Tolino dont un résumé se trouve plus loin dans ce wiki. Ainsi, notre objectif était d'implanter ce même calculs de 4 indicateurs mais totalement avec des GeoDataFrame en Python, sans utiliser QGIS. Ces indicateurs ont pour but l'aide à la décision, il ne s'agit pas de déterminer quel toit peut être végétalisé dans l'absolu mais plutôt de comparer les toîts sur la zone étudiée afin de déterminer quels sont les toîts à végétaliser en priorité. 

Pour réaliser cette implémentation, nous nous sommes appuyés sur le module `t4gpd` développé par Thomas Leduc, un module dont l'objectif est de faciliter l'analyse spatiale en python, en complément de `GeoPandas`. Nous avons aussi utilisé les modules `Geopy` et `pysolar`. Le premier est utilisé afin de calculer des distances entre deux points situés à la surface de la terre et le deuxième afin de simuler les rayons du soleil qui atteignent un certain point sur Terre. 

## Critères choisis

Ces indicateurs sont les suivants : 
- **Efficacité thermique**
- **Réduction de l'îlot de chaleur**
- **Surface verte visible** depuis les bâtiments alentours 
- **Ensoleillement du toît**, indispensable pour faire pousser les plantes. 

Nous avons choisi de ne pas créer de nouveaux indicateurs, le travail d'adaptation et d'implantation de ceux-ci étant déjà conséquent. De plus, nous avons pensé ces indicateurs tour à fait adaptés à notre projet. En effet, le plan Canopée a pour but de rendre l'espace public plus agréable et respirable, notamment en été. C'est pourquoi l'indicateur de réduction de l'îlot de chaleur est particulièrement pertinent. 

## Traitements préalables 
On utilise la zone entière de notre projet, à savoir un buffer d'1km autour de l'Iris correspondant à la gare de Part-Dieu. Grâce à un fichier shapefile présent sur l'opendata du Grand Lyon, nous avons pu récupérer les toits plats sur cette zone. 

Par ailleurs, la législation - pour des raisons liées aux risques incendie - interdit de placer la structure permettant de végétaliser le toit trop proche du bord de ce toit. On applique donc un `buffer` qui permet de réduire les zones de 50cm sur les bords.
 
Ensuite, il est généralement recommandé d'installer un toit végétalisé sur des toits de surface suffisamment conséquente, c'est pourquoi on filtre les élements pour ne garder que ceux de plus de 50m2. 

## Etude en Python

### Efficacité thermique
Un premier indicateur qui permet de quantifier l'interet d'un toit végétalisé est l'efficacite thermique (**ET**). Cette efficacité est définie dans le mémoire de Barbara Tolino par l'économie d'énergie relative réalisée pour un bâtiment avec un toit végétalisé par rapport au même bâtiment sans toit végétal afin de présenter une même température de l'air dans le bâtiment. 

Cette efficacité thermique est liée au **RER** (Roof to Envelope Ratio) du bâtiment à savoir le rapport entre la surface du toit et la surface de son enveloppe (somme des surfaces de son toit et de ses façades laterales). 
On calcule donc ce **RER** en approximant que la surface des façades laterales est égale au périmètre multiplié par la hauteur totale du bâtiment. Cette aproximation ne permet pas de prendre compte des asymétries du bâtiment mais comme nous travaillons uniquement sur des toits plats nous pouvons supposer de manière raisonnable que ces bâtiments sont pour la majorité parallépidiques ou s'en rapprochent. 

Ensuite, nous réutilisons la formule d'efficacité thermique ainsi que la valeur des coefficients de cette équation présentée par Barbara Tolino dans son mémoire, elle-même s'appuyant sur les travaux de *Martens et al. (2008)*. Nous avons alors créé **ET**, notre coefficient d'efficacité thermique. Plus il est élevé, plus l'installation d'un toit végétalisé permettrait de réduire les besoins énergétiques du bâtiment. 

### Réduction de l'îlot de chaleur

## Limites de la méthode 

Une des pistes d'amélioration de cette méthode est l'ajustement des coefficients permettant d'obtenir l'indicateur total. Notre objectif de base était plus de créer une carte pour chaque indicateur qui se compléteraient pour l'aide à la décision, pas forcément un indicateur global. Cependant, afin de pouvoir incorporer ce travail avec celui des autres et présenter toutes les données sur la même carte, il fallait pouvoir créer cet indicateur global.

De plus, les données de l'opendata de Lyon sur les toits plats ne sont peut-être pas forcément représentatives de la réalité actuelle puisqu'elles datent de 2015. Par exemple, un des toits près de la gare est contenu dans ces données alors qu'il semble avoir été détruit depuis (cf Google Street View, où l'on peut voir les travaux de démolition). Ainsi, certaines surfaces considérés comme toits plats ne sont pas forcément contenus dans la donnée des bâtiments utilisée dans le reste du projet. 

Pour ce qui est du code, la structure de certaines fonctions me forçait à créer de nouveaux dataframes, ce qui peut poser un problème de confusion à la lecture du script. 

Par ailleurs, le code est relativement long à tourner (aux alentours de 45min pour la zone complète). Il faut donc prendre cela en compte lors de son utilisation.  