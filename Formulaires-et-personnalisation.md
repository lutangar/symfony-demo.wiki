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
Grâce au type de champs `collection` il est aussi possible d'imbriqué une collection :   http://symfony.com/fr/doc/current/reference/forms/types/collection.html

Par exemple : 
`$builder->add('medias', 'collection', array('type' => new MediaType()));`

Pour aller plus loin, et permettre l'ajout de nouveaux `medias` depuis le formulaire, se référer à la documentation officiel :  
http://symfony.com/fr/doc/current/cookbook/form/form_collections.html#autoriser-de-nouveaux-tags-avec-le-prototypage


## Validation

Symfony dispose par défaut de 2 niveaux de validations :
* validation html5
* validation PHP

### Validation avec les annotations  
http://symfony.com/fr/doc/current/book/validation.html  

Tout d'abord indiquer à Symfony la méthode de validation utilisée :  
````
# app/config/config.yml
framework:
    validation: { enable_annotations: true }
````

Les assertions pour la validation en annotation sont décrite dans les entités elles mêmes :
````
// Acme/BlogBundle/Entity/Author.php
use Symfony\Component\Validator\Constraints as Assert;

class Author
{
    /**
     * @Assert\NotBlank()
     * @Assert\Length(min = "3")
     */
    protected $firstName;

    /**
     * @Assert\Date()
     */
    protected $birthday;

   /**
    * @Assert\Email(groups={"registration"})
    */
    protected $email;

    /**
    * @Assert\NotBlank(groups={"registration"})
    * @Assert\Length(min=7, groups={"registration"})
    */
    protected $password;

    /**
    * @Assert\Length(min = "2")
    */
    protected $city;

    /**
     * @Assert\True(message = "Le mot de passe et le prénom doivent être différents")
     */
    public function isPasswordLegal()
    {
        // return true or false
    }
}
````

Dans cet exemple nous avons aussi spécifié des groupes de validation, car en pratique certaines validations n'auront lieu que sur un formulaire particulier. Pour un informer un formulaire du **groupe de validation** à utiliser nous pourrons préciser l'option suivante dans notre formulaire :  
````
    public function setDefaultOptions(OptionsResolverInterface $resolver)
    {
        return array(
            ...
            'validation_group' => array('mon_groupe_de_validation'),
        );
    }
````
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