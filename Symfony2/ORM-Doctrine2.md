## Héritage
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html

### Mapped Superclasses
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html#mapped-superclasses

Une mapped superclass est une classe abstraite ou concrète qui fournit des informations de mapping à ses sous-classes, **MAIS** celle-ci n’est pas entité elle-même.

Pour les annotation spécifiques voir :
* http://docs.doctrine-project.org/en/latest/reference/annotations-reference.html#mappedsuperclass


### Héritage table unique (Single table inheritance)
> http://docs.doctrine-project.org/en/2.0.x/reference/inheritance-mapping.html#single-table-inheritance

Single Table Inheritance is an inheritance mapping strategy where all classes of a hierarchy are mapped to a single database table. In order to distinguish which row represents which type in the hierarchy a so-called discriminator column is used.

### Héritage tables multiples (Multiple table inheritance)