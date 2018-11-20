# Chapitre 1 : ORM Doctrine
### Pour ajouter des champs : _ObjectManager_

```php
$this->getDoctrine()->getManager();  #objet du 'ObjectManager'
$em->persist($property);
$em->flush();
```

### Pour récupérer des entrées : _Repository_
```php
private $repo
public function __construct(PropertyRepository $repo)
{
   $porperty = $this->repo = $repo; 
}

public function index()
{
   $this->repo = findAll();
}
```

## Utilisation du Repository (créer ses propres requêtes) 
* QueryBuilder 
```php
public function findAllVisible()
{
   return $this->createQueryBuilder('p');
            ->where('p.sold = false');
            ->getQuery();
            ->getResult();
}
```

## Bonus : Création d'un Slug - redirection

* On utilise _slugify_ dans la bibli *packagist*
```php
/**
* @Route("/biens/{slug}-{id}", name="property.show")
*/
public function biens(Porperty $property, string slug)
{
  $property->$this->em;
  if($property->getSlug() !== $slug){
    redirectToRoute("property.show", [
     'id' = propery.getId(),
     'slug' = property.getSlug()
    ]);
}
```
