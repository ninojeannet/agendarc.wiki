# Cahier des charges Agend'Arc

David Da Silva, Kevin Laipe, John Leuba & Nino Jeannet
INF3-dlmB
2019 / 2020

## Agend'Arc
Agend'Arc est une application web permettant aux utilisateurs de gérer un agenda. Cela comprend la création/modification de calendrier en ajoutant / modifiant des entrées.

## Fonctionnalités
Les fonctionnalités principales sont les fonctionnalités sur lesquelles nous allons nous concentrer le plus et celles qui devront impérativement être réalisées à la fin du projet. Les fonctionnalités secondaires sont celles que l'on aimerait réaliser mais que nous implémenterons seulement si le délai restant le permet.

### Fonctionnalités principales
* login
* 3 rôles différents (admin, organisateur, participant)
* Page de profil
* Sign up (création d'utilisateur)
* Création de calendrier
* Ajout d'entrées dans le calendrier
* Recherche d'utilisateurs et pagination
* Recherche de calendrier
* Calendrier publique / privée


### Fonctionnalités secondaires
* Rappel d'événement par mail
* Notifications de mise à jour des calendrier

### Description des rôles
#### Admin
* Tous les droits
* Gestion des calendriers (ajout, création, supression, modification)
* Gestion des participants (Gestion des droits utilisateurs sur les calendriers)
* Gestion des rôles

#### Organisateur
* Création et gestion des calendriers lui appartenant
    * Gestion des droits utilisateurs
* Ajout d'entrées dans les calendriers

#### Participant
* S'inscrivent aux calendriers
* Visualisation de calendrier ( en lecture )
* Ajout d'entrées dans les calendriers (si droit de modification)