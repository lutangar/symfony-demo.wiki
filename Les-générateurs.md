## Génération des entités
http://symfony.com/fr/doc/current/cookbook/doctrine/reverse_engineering.html

Pour générer toutes les entités d’un *bundle* :  
`php app/console doctrine:generate:entitities NalodsExtranetMyBundle`

Pour générer une entité en particulier nous pourrons utiliser :  
`php app/console doctrine:generate:entitity NalodsExtranetMyBundle:MyEntity`

> /!\ Le générateur est juste une aide, il ne faut pas en abuser et ne pas considérer 
> le code ainsi généré comme un absolu.
> Modifier le code au besoin et une fois arrivé à un résultat satisfaisant, il conviendra de ne plus 
> utiliser cette commande pour pour mettre à jour vos entités. 

## Génération de la base de données
* Création :  
`php app/console doctrine:schema:create`
* Mis à jour :  
`php app/console doctrine:schema:update --force`
* Suppression des tables :  
`php app/console doctrine:schema:drop --force`

## Génération des formulaires
Ensuite nous allons générer nos formulaires pour chaque entité :  
`php app/console generate:doctrine:form NalodsExtranetMyBundle:MyEntity`

> /!\ Dans le cas d’entités héritées, privilégier la génération du formulaire de l’entité la plus haute, 
> ensuite créer à la mains les différents formulaires hérités en se basant sur la hiérarchie de vos entités.

## Génération des contrôleurs
Et enfin générer nos contrôleurs CRuD pour chaque entité :  
`php app/console generate:doctrine:crud`

> /!\ Comme pour les entités, le code généré pourra convenir à la mise en place d'un projet
> mais il conviendra de l'adapter aux besoins.