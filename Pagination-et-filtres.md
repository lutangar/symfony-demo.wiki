Sur la base des *controllers* précédemment générés:  
https://github.com/JohanDufour/formation/wiki/Les-générateurs#génération-des-contrôleurs

Il existe un très bon *bundle* qui permet de paginer une grande variété d'objet et de créer des liens de tris très facilement:  
https://github.com/KnpLabs/KnpPaginatorBundle

## Pagination

Une fois une instance de *paginator* récupéré nous pourrions avoir le code suivant dans un *controller* par exemple :  
````
$objetsPagines = $paginator->paginate(
    $objetsNonPagines,
    $request->query->get('page', 1), // numéro de page
    10 // limite par page
);
````

Comme cité précédemment `$objetsNonPagines` pourrait très bien être une instance de `query`, `QueryBuilder`, `ArrayCollection` ou bien un `array`. 

> Dans une recherche de performance, mieux vaut privilégié la pagination d'un objet relatif aux requêtes
> Doctrine (`query`, `QueryBuilder`, etc...), ainsi seulement le sous-ensemble des données utile à 
> l'affichage sera rapatrié.

Et l'`$objetsPagines` implémente quand à lui `Iterator` et `ArrayAccess` et  sera donc manipulé, de manière transparente, comme la liste originale:  
````
<table>
   ...
  <tbody>
  {% for article in objetPagine %}
    <tr {% if loop.index is odd %}class="color"{% endif %}>
      <td>{{ article.id }}</td>
      <td>{{ article.title }}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>
````

Et pour la **pagination** :
````
{{ knp_pagination_render(pagination) }}
````

## Tris

Le *KnpPaginatorBundle* permet de plus, de facilement mettre en place des tris, par exemple sur vos entêtes de colonnes :
````
...
<thead>
<tr>
  <th>{{ knp_pagination_sortable(pagination, 'Id', 'a.id') }}</th>
  <th{% if pagination.isSorted('a.Title') %} class="sorted"{% endif %}>
    {{ knp_pagination_sortable(pagination, 'Title', 'a.title') }}
  </th>
</tr>
</thead>
...
````

## Filtres

https://github.com/knplabs/KnpPaginatorBundle/issues/25