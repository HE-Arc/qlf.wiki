# Projet de Développement Web

## Cahier des charges

Développement d'une API REST avec le framework PHP Laravel et d'une application client utilisant cette API. Dans un premier temps, cette API permet à un client web ainsi qu'à une application client Android (développée dans le cadre du cours de développement mobile) d'accéder à des fiches de jeux de société stockées dans une base de données. En fonction du temps à disposition, diverses autres fonctionnalités seront ajoutées à l'API.

## Objectifs principaux

* Backend
  * Implémentation de l'API :
    * Accéder aux différentes fiches de jeux disponibles
    * Télécharger une fiche de jeu afin de l'utiliser
  * Mise en place de la base de données :
    * Création des tables et leurs relations
    * Liaison avec l'application web
* Frontend
  * Affichage des fiches de jeux disponibles
  * Téléchargement d'une fiche (afin de l'utiliser)
  * Édition d'une fiche (remplir, modifier les cellules en fonction de l'état de la partie)
  * Design de l'application

## Objectifs secondaires

* Backend
  * Compte utilisateur (pseudo, mot de passe, photo de profil, préférences)
  * Parties synchronisées
  * Amis (ajouter, supprimer, visualiser liste)
  * Historique des parties
* Frontend
  * Simulation d'aléatoire (lancé de pièce, de dés, etc)
  * Création et édition de fiches de jeux
  * PWA

## Spécifications

* Framework PHP Laravel 6.4
* Base de données relationnelle
* Frontend Vue.js (à confirmer)