# Chapitre 1 : ORM Doctrine
### Pour ajouter des champs : _ObjectManager_

```php
$this->getDoctrine()->getManager();  #objet du ObjectManager
$em->persist($porperty);
$em->flush();
```

### Pour récupérer des entréer : _Repository_
```php
private $repo
public function construct(PropertyRepository $repo)
{
   $porperty = $this->repo = findAll(); 
}

public function index()
{
   $this->repo = find(1);
}
```

## Utilisation du Repository (créer ses propres requêtes) 
* QueryBuilder 
```php
public function findAllVisible()
{
   return $this->createQueryBuilder('p');
            #andWhere(p.sold = false);
                     ->getQuery();
   $this->getResult();
}

