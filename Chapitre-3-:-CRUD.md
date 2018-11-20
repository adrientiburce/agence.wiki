## 1. Créer un CRUD - (create, reade, update, delete)

### 1) Créer un Bien

### 1) Supprimer un Bien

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
