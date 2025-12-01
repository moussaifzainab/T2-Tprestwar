# TP – Service Web REST avec Spring Boot

Ce projet est un TP de développement d’un service Web REST avec Spring Boot.
Il propose une API permettant de gérer des articles à travers les opérations CRUD et illustre les principes fondamentaux de l’architecture REST.

## Fonctionnalités principales

* Implémentation d’une API REST (GET, POST, PUT, DELETE)
* Architecture en couches : Controller, Service, DAO
* Validation des données via Bean Validation
* Gestion centralisée des exceptions avec `@ControllerAdvice`
* Production des réponses en JSON et XML
* Tests unitaires et d’intégration
* Utilisation de plusieurs profils Spring (dev, integ, prod)

## Endpoints de l’API

Base URL : `http://localhost:7777/api/articles`

| Méthode | Endpoint     | Description                        |
| ------- | ------------ | ---------------------------------- |
| GET     | /all         | Récupérer tous les articles        |
| GET     | /id/{id}     | Récupérer un article par ID        |
| GET     | ?id=1        | Récupérer un article via paramètre |
| POST    | /create      | Ajouter un nouvel article          |
| PUT     | /update/{id} | Modifier un article existant       |
| DELETE  | /delete/{id} | Supprimer un article               |

## Lancement du projet

Compilation et exécution :

```
mvn clean install
mvn spring-boot:run
```

L’application démarre sur le port défini dans `application.properties`.

## Tests

* Tests unitaires : MockMvc et Mockito
* Tests d’intégration : TestRestTemplate
* Tests Postman pour vérifier le comportement réel de l’API

## Dépôt GitHub

[https://[github.com/moussaifzainab/T3-Tpdatares](https://github.com/moussaifzainab/T2-Tprestwar)
