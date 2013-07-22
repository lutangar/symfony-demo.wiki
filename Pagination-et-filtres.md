Sur la base des *controllers* précédemment générés:  
https://github.com/JohanDufour/formation/wiki/Les-générateurs#génération-des-contrôleurs

Il existe un très bon *bundle* qui permet de paginer une grande variété d'objet et de créer des liens de tris très facilement:  
https://github.com/KnpLabs/KnpPaginatorBundle

## Pagination

Dans
````
$objetPagine = $paginator->paginate(
    $objetNonPagine,
    $request->query->get('page', 1), // numéro de page
    10 // limite par page
);
````

## Tris


## Filtres