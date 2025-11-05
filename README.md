Mini API CRUD avec Django REST Framework

Ce projet met en place une petite API REST construite avec Django et Django REST Framework (DRF).
L’objectif est de proposer un exemple simple d’application permettant de gérer une ressource Movie (film) via des endpoints REST sécurisés, avec authentification, pagination et filtrage.

Requirements

Python 3.6+

Django 3.1

Django REST Framework

djangorestframework-simplejwt

Installation

Après avoir cloné le dépôt, il est recommandé de créer un environnement virtuel afin d’isoler les dépendances du projet.

Créer l’environnement :

python -m venv env

Activer l’environnement (selon votre système) :

source env/bin/activate # macOS / Linux
env\Scripts\activate # Windows

Installer les dépendances :

pip install -r requirements.txt

Lancer le serveur de développement :

python manage.py runserver

Le projet sera accessible à l’adresse :
http://127.0.0.1:8000/

Structure de l’API

Cette API suit une organisation RESTful.
Les endpoints permettent de gérer la ressource principale : Movie.

Endpoint HTTP Method CRUD Action Description
/api/v1/movies/ GET READ Récupère la liste de tous les films
/api/v1/movies/<id>/ GET READ Affiche un film spécifique
/api/v1/movies/ POST CREATE Crée un nouveau film
/api/v1/movies/<id>/ PUT UPDATE Met à jour un film existant
/api/v1/movies/<id>/ DELETE DELETE Supprime un film

Chaque film est associé à un utilisateur (le créateur).
Seul le créateur peut modifier ou supprimer ses propres films.

Utilisation

Les requêtes peuvent être testées avec :

Postman

HTTPie

curl

Installer httpie :

pip install httpie

Démarrer le serveur :

python manage.py runserver

Authentification et utilisateurs

Seuls les utilisateurs authentifiés peuvent interagir avec l’API.

1. Création d’un compte utilisateur :
   http POST http://127.0.0.1:8000/api/v1/auth/register/ \
   email="email@email.com" username="USERNAME" \
   password1="PASSWORD" password2="PASSWORD"

2. Récupération du token JWT :
   http POST http://127.0.0.1:8000/api/v1/auth/token/ \
   username="USERNAME" password="PASSWORD"

La réponse contient deux tokens :

{
"refresh": "<refresh_token>",
"access": "<access_token>"
}

3. Accès aux endpoints protégés :
   http GET http://127.0.0.1:8000/api/v1/movies/ \
   "Authorization: Bearer {ACCESS_TOKEN}"

Exemples de commandes

# Récupérer tous les films

http GET http://127.0.0.1:8000/api/v1/movies/ "Authorization: Bearer {TOKEN}"

# Récupérer un film spécifique

http GET http://127.0.0.1:8000/api/v1/movies/{id}/ "Authorization: Bearer {TOKEN}"

# Créer un film

http POST http://127.0.0.1:8000/api/v1/movies/ \
"Authorization: Bearer {TOKEN}" \
title="Avengers" genre="Action" year=2012

# Mettre à jour un film

http PUT http://127.0.0.1:8000/api/v1/movies/{id}/ \
"Authorization: Bearer {TOKEN}" \
title="Avengers: Endgame" genre="Action" year=2019

# Supprimer un film

http DELETE http://127.0.0.1:8000/api/v1/movies/{id}/ \
"Authorization: Bearer {TOKEN}"

Pagination

La pagination est activée par défaut avec une taille de page de 10 éléments.
Il est possible de modifier cette taille grâce au paramètre page_size.

Exemples :

http GET http://127.0.0.1:8000/api/v1/movies/?page=1 "Authorization: Bearer {TOKEN}"
http GET http://127.0.0.1:8000/api/v1/movies/?page=2&page_size=5 "Authorization: Bearer {TOKEN}"

Filtres

L’API permet de filtrer les films selon leurs attributs :

http GET http://127.0.0.1:8000/api/v1/movies/?title=Inception "Authorization: Bearer {TOKEN}"
http GET http://127.0.0.1:8000/api/v1/movies/?year=2020 "Authorization: Bearer {TOKEN}"
http GET http://127.0.0.1:8000/api/v1/movies/?genre=Action "Authorization: Bearer {TOKEN}"
http GET http://127.0.0.1:8000/api/v1/movies/?creator__username=admin "Authorization: Bearer {TOKEN}"

Les filtres peuvent être combinés :

http GET http://127.0.0.1:8000/api/v1/movies/?year__gt=2015&genre=Action "Authorization: Bearer {TOKEN}"

Règles d’accès

Chaque film est lié à un créateur.

Seuls les utilisateurs authentifiés peuvent créer ou consulter des films.

Un utilisateur ne peut modifier ou supprimer que ses propres films.

Les requêtes non authentifiées sont refusées.

À propos

Projet réalisé dans le cadre d’un exercice Django / DRF visant à mettre en œuvre :

une structure Django REST complète,

un modèle principal avec CRUD,

une pagination fonctionnelle,

et une gestion d’authentification sécurisée via JWT.
