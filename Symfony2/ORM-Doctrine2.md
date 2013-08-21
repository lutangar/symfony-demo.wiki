## Héritage
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html

### Mapped Superclasses
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html#mapped-superclasses

Une *mapped superclass* est une classe abstraite ou concrète qui fournit des informations de *mapping* à ses sous-classes, **MAIS** celle-ci n’est pas une entité elle-même.

Pour les annotation spécifiques voir :
* http://docs.doctrine-project.org/en/latest/reference/annotations-reference.html#mappedsuperclass


### Héritage table unique (Single table inheritance)
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html#single-table-inheritance

Single Table Inheritance is an inheritance mapping strategy where all classes of a hierarchy are mapped to
a single database table. In order to distinguish which row represents which type in the hierarchy a 
so-called discriminator column is used.

### Héritage tables multiples (Class table inheritance) 
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html#class-table-inheritance

## Relations

### *OneToMany* unidirectionnelle 

Pour mettre en place une relation *OneToMany* unidirectionnelle avec Doctrine, il faut passer par une relation *ManyToMany* unidirectionnel. Voir les annotations correspondantes sur la documentation officielle de Doctrine :
* http://docs.doctrine-project.org/en/2.0.x/reference/association-mapping.html#many-to-many-unidirectional

### Relation en tant qu'entité

Lorsque 2 entités sont reliés par une relation *many to many* et que vous souhaitez ajouté une propriété à cette relation, il sera nécessaire de créer l'entité de cette relation explicitement.

En considérant la relation *many to many* comme une entité elle-meme, nous n'avons en fait pas 2, mais 3 entités, liées entre elles par une relation *one-to-many* et une *many-to-one*.

En bref, quand une relation **à des données**, ce n'est **plus** une relation.

Voir :
* http://stackoverflow.com/questions/3542243/doctrine2-best-way-to-handle-many-to-many-with-extra-columns-in-reference-table
* https://groups.google.com/forum/#!topic/doctrine-user/0dh8lgUudvc

## Comportements 

Pour les amateurs des *behaviours* Symfony1, voici un *bundle* qui ajoutera l'équivalent dans vos projet Symfony2, un *must*.  
https://github.com/stof/StofDoctrineExtensionsBundle.

* Timestampable
Permet de remplir automatiquement les dates de créations et d'édition de vos entités
* Blameable
Permet de remplir automatiquement le dernier utilisateur ayant modifié une entité
* Translatable, Translations
Permet de préciser les propriétés devant etre traduites
* Slug
Permet la génération d'un *slug*, identifiant textuel, permettant d'identifier vos entités de manière unique

> Cette extension tire pleinement partie des *listeners* Symfony. 

Voici un exemple complet de l'implémentation, en annotations, de ces *behaviours* sur une entité :
* https://github.com/l3pp4rd/DoctrineExtensions/blob/master/example/app/Entity/Category.php