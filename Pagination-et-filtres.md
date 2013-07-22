Sur la base des *controllers* précédemment générés:  
https://github.com/JohanDufour/formation/wiki/Les-générateurs#génération-des-contrôleurs

Il existe un très bon *bundle* qui permet de paginer une grande variété d'objet et de créer des liens de tris très facilement:  
https://github.com/KnpLabs/KnpPaginatorBundle

## Pagination

Une fois une instance de *paginator* récupéré nous pourrions avoir le code suivant dans un *controller* par exemple :  
````
$objetPagine = $paginator->paginate(
    $objetNonPagine,
    $request->query->get('page', 1), // numéro de page
    10 // limite par page
);
````

Comme cité précédemment `$objetNonPagine` pourrait très bien être une instance de `query`, `QueryBuilder`, `ArrayCollection` ou bien un `array`. Dans une recherche de performance, mieux vaut privilégié la pagination d'un objet relatif aux requêtes Doctrine (`query`, `QueryBuilder`, etc...), ainsi seulement le sous-ensemble des données utile à l'affichage sera rapatrié.

Et l'`$objetPagine` implémente quand à lui `Iterator` et `ArrayAccess` et  sera donc manipuler, de manière transparente, comme la liste originale.

## Tris


## Filtres