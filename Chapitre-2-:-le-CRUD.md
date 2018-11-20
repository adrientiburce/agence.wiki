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
* @Route("/admin/biens/create", name="admin.property.edit")
*/
public function new(Request $request)
{
    $property = new Property;
    $form->createForm(PropertyType::class, $property);
    $form->handleRequest();
    if($form->isValid() && $form->isSubmitted()){
        $manager->persist($property);
        $manager->flush();
    }

    return $this->return("admin/propert/edit.html.twig",[
        'property' => $property,  #property vide
        'form' => $form->createView(),
    ]);
}
```

### 3) Update un Bien

```php 
/**
* @Route("/admin/{id}", name="admin.property.edit")
*/
public function edit(Porperty $property, Request $request)
{
   $form = $this->createForm(PropertyType::class, $property);
   $form->handleRequest();
    if($form->isValid() && $form->isSubmitted()){
        $manager->flush();
        redirectToRoute("admin.property.index");
    }

   return $this->return("admin/property/edit.html.twig",[
   'property' => $property,
   'form' => $form->createView(),
   ]);
}
```

### 4) Supprimer un Bien

* Il faut utiliser la méthode delete en *annation* afin d'utiliser la même route que `edit`

```php
/*
* @Route("admin/{id}, name="admin.property.delete", methods='DELETE')
*/
public function delete(Property $property);
{
    $manager->remove($property);
    $manager->flush();

    return $this->redirectToRoute("admin.property.index");
}
```
<form method="post", action="{{ path('admin.property.delete', {'id': property.id} )}}">
    <input typpe="hidden" name="_method">
    <button type="submit"> Supprimer </button>
</form>

* puis dans le template twig : 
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
