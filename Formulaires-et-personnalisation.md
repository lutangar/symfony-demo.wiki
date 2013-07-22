## Généralités

Pour un rappel du fonctionnement des classes de formulaire lire la page sur les formulaires de la documentation officiel :  
* Classes de formulaire :  
http://symfony.com/fr/doc/current/book/forms.html#creer-des-classes-de-formulaire
* Traitement de la persistance des données :  
http://symfony.com/fr/doc/current/book/forms.html#formulaires-et-doctrine

## Type de champs

Sur la base des classes de formulaires précédemment générés:  
https://github.com/JohanDufour/formation/wiki/Les-générateurs#génération-des-contrôleurs

Il conviendra de configurer les champs selon vos besoins. Tout les types de champs de formulaires et leur documentation sont visibles à cette adresse :  
http://symfony.com/fr/doc/current/reference/forms/types.html

## Imbrication de formulaires

### Imbriquer un formulaire unique
`$builder->add('media', new MediaType());`

### Imbriquer une collection de formulaires  
http://symfony.com/fr/doc/current/cookbook/form/form_collections.html
`$builder->add('medias', 'collection', array('type' => new MediaType()));`

## Template twig

Affichage du formulaire en une ligne :  
````
{{ form(form) }}
````  

Affichage de chaque champs à la main :  
````
{{ form_start(form) }}
    {{ form_errors(form) }}
        {{ form_label(form.task) }}
        {{ form_errors(form.task) }}
        {{ form_widget(form.task) }}

        {{ form_label(form.dueDate) }}
        {{ form_errors(form.dueDate) }}
        {{ form_widget(form.dueDate) }}
<input type="submit" />
{{ form_end(form) }}
````