# Public Jobs Lab

## Présentation

Public Jobs Lab est une plateforme construite autour d'une architecture microservices moderne.

Ce projet a pour objectif de concevoir une plateforme robuste, modulaire et évolutive en s'appuyant sur des pratiques de développement utilisées en entreprise.

La simplicité est privilégiée. Les fonctionnalités et les composants techniques sont ajoutés uniquement lorsqu'un besoin réel apparaît.

Les principaux sujets abordés sont :

* Java 25
* Spring Boot
* gRPC et Protocol Buffers
* Kafka
* PostgreSQL
* Docker
* Angular
* Domain-Driven Design (DDD)
* Clean Architecture
* CQRS

---

# Organisation des dépôts

Chaque dépôt possède une responsabilité unique.

## `platform`

Le dépôt `platform` contient l'ensemble de l'infrastructure nécessaire au fonctionnement de la plateforme.

Il regroupe notamment :

* Docker Compose
* API Gateway
* Kafka
* Réseaux Docker
* Outils d'observabilité
* Documentation technique

Ce dépôt ne contient aucune logique métier.

---

## `*-service`

Les dépôts se terminant par `-service` correspondent aux microservices métiers.

Exemples :

* `identity-service`
* `job-offer-service`
* `application-service`
* `notification-service`

Chaque microservice :

* possède un domaine métier unique ;
* possède sa propre base de données ;
* peut être développé indépendamment des autres services ;
* communique avec les autres microservices via gRPC et Kafka.

---

## `platform-*`

Les dépôts commençant par `platform-` correspondent aux bibliothèques techniques partagées entre plusieurs microservices.

Exemples :

* `platform-http-starter`
* `platform-grpc-starter`
* `platform-security-starter`

Ces bibliothèques permettent de mutualiser les aspects techniques de la plateforme.

Elles ne doivent jamais contenir de logique métier.

---

## `*-frontend`

Les dépôts se terminant par `-frontend` correspondent aux applications clientes.

Exemple :

* `public-jobs-frontend`

Les applications frontend communiquent avec la plateforme via des clients générés à partir des fichiers Protocol Buffers.

---

# Principes d'architecture

Les règles suivantes s'appliquent à l'ensemble des dépôts :

* un dépôt possède une responsabilité unique ;
* un microservice possède un domaine métier unique ;
* chaque microservice possède sa propre base de données ;
* le code métier n'est jamais partagé entre plusieurs microservices ;
* les préoccupations techniques peuvent être mutualisées au travers de bibliothèques dédiées ;
* les microservices doivent pouvoir être développés indépendamment lorsque cela est possible.

---

# Conventions

## Nommage des dépôts

Les dépôts suivent les conventions suivantes.

| Type                   | Convention   | Exemple                 |
| ---------------------- | ------------ | ----------------------- |
| Infrastructure         | `platform`   | `platform`              |
| Microservice           | `*-service`  | `identity-service`      |
| Bibliothèque technique | `platform-*` | `platform-http-starter` |
| Frontend               | `*-frontend` | `public-jobs-frontend`  |

---

## Versionnement

L'ensemble des projets utilisant Maven suivent le versionnement sémantique (Semantic Versioning).

```text
MAJOR.MINOR.PATCH
```

Exemples :

* `1.0.0`
* `1.1.0`
* `1.1.1`
* `2.0.0`

Les changements incompatibles incrémentent la version majeure.

Les nouvelles fonctionnalités compatibles incrémentent la version mineure.

Les corrections de bugs incrémentent la version corrective.

---

## Convention Maven

Tous les projets Java utilisent le même espace de noms Maven.

```text
groupId : io.github.publicjobslab
```

Chaque projet définit son propre `artifactId`.

Exemples :

```text
io.github.publicjobslab:platform-http-starter
io.github.publicjobslab:identity-service
```

---

## Licence

Tous les dépôts de l'organisation utilisent la licence MIT.

---

## Workflow Git

Les développements sont réalisés sur des branches dédiées.

Les modifications sont intégrées dans `main` via une Pull Request.

L'organisation utilise exclusivement le mode de fusion **Squash** afin de conserver un historique clair et lisible.

---

# Stack technique

| Couche           | Technologie            |
| ---------------- | ---------------------- |
| Backend          | Java 25, Spring Boot   |
| Communication    | gRPC, Protocol Buffers |
| Messaging        | Kafka                  |
| Base de données  | PostgreSQL             |
| Frontend         | Angular                |
| Conteneurisation | Docker                 |
| Build            | Maven                  |
| CI/CD            | GitHub Actions         |
