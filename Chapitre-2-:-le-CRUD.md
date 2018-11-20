## 1. Créer un CRUD - (create, reade, update, delete)

### 0) Créer une page d'administration

On créer une page `/admin` qui va gérer tout le Crud 
```php 
/**
* @Route("/admin", name="admin.property.index")
*/
public function index()
{
    $property = $this->repository->findAll();
    return $this->render("admin/property/index.html.twig", compact('properties'));
}
```

### 1) Créer un Bien
- formulaire pour à la fois *créer* et *éditer* 
- on crée un form : `php bin/console make:form`

```php 
/**
* @Route("/edit/{id}", name="admin.property.edit")
*/
public function edit(Porperty $property)
{
   if($propery->getId != 0){
    $property = new Propery; 
   }
   return $this->return("admin/property/edit.html.twig",compact('properties'));
}
```
### 3) Update un Bien

### 4) Supprimer un Bien
___________________________________

## Améliorer le form : 
#### Traduction des labels
#### Ajouter des `value` 




### NB : erreur sur le form de connexion 

1. Gestion des erreurs sur le form de *connexion*

```
php bin/console debug: ..
```
2. Il faut donc changer le chemin afin d'accéder aux erreurs renvoyés par le form : 
```yaml
#security.yaml
logout: 
        path: /logout
        target: /
```
