# TP29 – Mise en place et manipulation de RabbitMQ avec Docker
1. Introduction

Ce TP a pour objectif de découvrir RabbitMQ, un broker de messages basé sur le protocole AMQP, en l’installant via Docker et en manipulant son interface web de management.
L’accent est mis sur la compréhension des concepts fondamentaux : exchange, queue, binding et messages.

2. Objectifs du TP

Les objectifs de ce TP sont les suivants :

Mettre en place RabbitMQ à l’aide de Docker

Comprendre la gestion des images Docker

Utiliser l’interface web RabbitMQ Management

Créer un exchange

Créer une queue

Réaliser un binding entre l’exchange et la queue

Publier un message

Lire les messages depuis la queue

3. Prérequis

Docker installé et fonctionnel

Navigateur web

Connaissances de base sur les systèmes distribués (optionnel)

4. Mise en place de RabbitMQ avec Docker

RabbitMQ est déployé à l’aide de l’image officielle incluant l’interface de management.

Image utilisée

rabbitmq:management

Ports exposés

5672 : communication AMQP

15672 : interface web de management

5. Accès à l’interface web

Une fois le conteneur lancé, l’interface web est accessible via :

http://localhost:15672

Identifiants par défaut

Username : guest

Password : guest

6. Manipulation via l’interface RabbitMQ Management
6.1 Création d’un Exchange

Accéder à l’onglet Exchanges

Créer un exchange de type direct

Nommer l’exchange (ex : simple_exchange)

6.2 Création d’une Queue

Accéder à l’onglet Queues

Créer une queue

Nommer la queue (ex : simple_queue)

6.3 Binding Exchange ↔ Queue

Accéder à la queue créée

Lier la queue à l’exchange

Définir une routing key (ex : simple.key)

6.4 Publication d’un Message

Accéder à l’exchange

Publier un message

Spécifier la routing key

Envoyer le message

6.5 Lecture des Messages

Accéder à la queue

Utiliser l’option Get Message(s)

<img width="2255" height="1432" alt="Screenshot 2025-12-23 140831" src="https://github.com/user-attachments/assets/60133d30-8434-4f7e-8cb7-9e1c7555e6c0" />

<img width="1099" height="591" alt="Screenshot 2025-12-23 141743" src="https://github.com/user-attachments/assets/399c01a9-e2a2-4576-91f5-b0075a74d367" />

