# Projet développement mobile/web

## Cahier des charges

Le projet consiste en une application web frontend/backend ainsi qu'une application mobile. 

L'application permettetra d'accéder à des fiches de jeux de société afin d'aider les joueurs à noter les scores ainsi que diverses informations quant au déroulement du jeu. Chaque joueur accède ainsi durant une partie à sa fiche personnelle. L'application permet d'accéder à différentes outils donnant la possibilité de mener à bien une partie de jeu tels que des lancers de dé ou des créations aléatoire d'équipe.

Ces fiches se mettront à jour grâce à une API développée dans le cours de développement Mobile et Web. 

Il y aura également une gestion d'utilisateur où l'on pourra ajouter des amis dans un groupe et avoir une fiche de jeu chacun. 

## Spécifications
- Base de données relationnelle
- Framework PHP Laravel
- Front-end avec React.js ou Vue.js
- API REST

## Objectifs principaux

* Mise en place d'une méthode de stockage des fiches de jeux et de parties
* API permettant de:
  * Accéder au marché, aux fiches de jeux
  * Créer ou accéder des parties
  * Modifier les champs (scores) d'une partie
  * Archiver une partie
* Application web permettant à l'utilisateur d'utiliser les différents points énoncés ci-dessus quant à l'API
* Gestion d'inscription, connexion permettant de premièrement accéder à l'historique de parties
* [Outils](#idées-doutils) pour accompagner les parties

## Objectifs secondaires

* Gestion d'amis:
  * Ajout d'amis
  * Création de groupes
* Création et édition des templates (fiches de jeux)

## Idées d'outils
* integer
    * Dice roller (Simple et custom)
    * Integer (btw m and n)
    * Coin flipper
    * Color card picker
* list
    * Randomize list
    * Pick someone from a list
    * Team generator
        * with custom team, custom number of members in each team
* time
    * Timer
    * Stopwatch