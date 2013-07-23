## Génération d'un nouveau bundle
`php app/console generate:bundle --namespace=Acme/BlogBundle --dir=src/`

## Génération des entités
http://symfony.com/fr/doc/current/cookbook/doctrine/reverse_engineering.html

Pour générer une entité et ses propriétés *from scratch* en mode interactif :  
`php app/console doctrine:generate:entity`

Pour générer les *getters* et les *setters* de **toutes les entités d’un bundle** :  
`php app/console doctrine:generate:entities AcmeStoreBundle`

Pour générer les *getters* et les *setters* **d'UNE entité en particulier** :
`php app/console doctrine:generate:entities Acme/StoreBundle/Entity/Product`

> /!\ Le générateur est juste une aide, il ne faut pas en abuser et ne pas considérer 
> le code ainsi généré comme un absolu.
> Modifier le code au besoin et une fois arrivé à un résultat satisfaisant, car en effet les 
> `getters/setters` manquants seront simplement ajoutés à la suite des votres.

## Génération de la base de données
* Création :  
`php app/console doctrine:schema:create`
* Mis à jour :  
`php app/console doctrine:schema:update --force`
* Suppression des tables :  
`php app/console doctrine:schema:drop --force`

> Si vous rencontrez une errreur **SQL**, il est possible de *dumper* les ordres de création de la base de 
> donnée à l'aide de la commande suivante :  
> `php app/console doctrine:schema:create --dump-sql`

## Génération des formulaires
Ensuite nous allons générer nos formulaires pour chaque entité :  
`php app/console generate:doctrine:form MyNamespaceMyBundle:MyEntity`

> /!\ Dans le cas d’entités héritées, privilégier la génération du formulaire de l’entité la plus haute, 
> ensuite créer à la mains les différents formulaires hérités en se basant sur la hiérarchie de vos entités.

## Génération des contrôleurs
Et enfin générer nos contrôleurs CRuD pour chaque entité :  
`php app/console generate:doctrine:crud`

> /!\ Comme pour les entités, le code généré pourra convenir à la mise en place d'un projet
> mais il conviendra de l'adapter aux besoins.