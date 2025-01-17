# Cahier des charges
## Contexte du projet
Dans le carde du cours "Développement Web II" nous devons réalisé un site en utilisant le framework Django et Vuejs. Le site devra posséder une base de données avec laquelle il communiquera.

L'objectif est de créer un site web proposant plusieurs mini-jeux. L'application devra inclure des classements publics pour chaque mini-jeu ainsi qu'un classement global du site. Des fonctionnalités secondaires concerneront d'autres jeux.

## Technologies
- Django
- Vuejs
- Quasar
- Phaser pour certains jeux
- HTML/CSS/Javascript
- Base de données SQL

## Objectifs principaux
### Gestion des utilisateurs
- Les utilisateurs devront pouvoir créer un compte ou se connecter à un compte existant via un système de gestion d'identité (e.g. email et mot de passe).
- Chaque utilisateur aura accès à ses différents scores et ses positions dans le classement.
### Menus et design de base
- Visualisation rapide de la liste des mini-jeux.
- Page dédiée au classement global du site.
- Classement sur chaque mini-jeu sur la liste.
- Accès aux paramètres de compte.
### Pour chaque mini-jeu
- Tableau des meilleurs scores adaptés selon le mini-jeu.
- Meilleur score sauvegardé pour chaque utilisateur.
- Graphiques de progression du joueur en fonction des anciens scores.
### Mini-jeux de base
- Memory, pleins de carte à regrouper par paires, le but étant de toutes les regrouper avec le moins de tentatives.
- Jeu de reflex, plusieurs cercles qui s'allumeront au hasard avec pour but de cliquer le plus vite dessus
- Jeu de cliques rapides, un bouton, un timer et un but : cliquer dessus le plus de fois possible avant que le temps soit écoulé

## Objectifs secondaires
### DactyloFast
- Jeu de dactylo, le but est de taper le plus vite sans faire d'erreur.
### Snake
- Un simple snake avec pour objectifs de manger le plus de pomme.
### Runner
- Un jeu inspirer du jeu T-Rex Game
### Casse briques
- Le jeu connu ou le but est de casses toutes les briques le plus vite possible avec une balle et une plateforme qui la fait rebondir