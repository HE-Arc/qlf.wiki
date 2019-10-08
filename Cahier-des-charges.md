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

* Création de la base de donnée et des tables.
* Faire un serveur Laravel REST
    * Le serveur contiendra des fiches de jeu que l'on peut utiliser
    * Le serveur aura aussi des user avec une gestion "d'ami" entre joueur
* Communication entre les groupes d'amis et leurs fiches dans un groupe
* Page web

## Objectifs secondaire

* Edition de fiche de score en ligne, pouvoir en créer, en upload depuis la page web

## Idées de features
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