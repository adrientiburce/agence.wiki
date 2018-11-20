## 1. Créer un CRUD

### Suppimer un Bien 

### Créer un formulaire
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
## 2. Gérer la validation 