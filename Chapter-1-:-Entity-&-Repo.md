# Chapitre 1 : ORM Doctrine
### Pour ajouter des champs : _ObjectManager_

```php
$this->getDoctrine()->getManager();  #objet du ObjectManager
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
            ->Where(p.sold = false);
            ->getQuery();
            ->getResult();
}
```

