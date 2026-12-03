# **Patron de conception MVC** *Model-View-Controller* 



Le Modèle-Vue-Controleur (MVC) est un modèle de conception souvent utilisé pour la conception d'interfaces utilisateur, notamment dans le développement de pages web.

Il sert à diviser la logique du code en trois parties reliées entre elles.

Celles-ci sont :
- le **_modèle_**, qui est la representation interne des informations. 
- la **_vue_**, qui permet aux utilisateurs de visualiser les informations.
- le **_contrôleur_**, qui gère le lien entre les deux précédentes


## **_Un peu d'histoire :_**

Créé en 1979 par Trygve Reenskaud au Xerox Palo Alto Research Center, pour Smalltalk-79 (_voir langage smalltalk_) afin de structurer des interfaces gérant de grands jeux de données, le patron MVC a introduit la séparation des responsabilités logicielles entre le modèle (données), la vue (affichage) et le contrôleur (gestion des entrées). D'abord pensé avec 4 parties (model, view, thing, editor), il est formalisé en MVC dans Smalltalk-80 puis réinterprété en 1988 par deux anciens employés de PARC, notamment au niveau de la vue et du contrôleur. Il en découle plusieurs variantes comme HMVC, MVP ou MVVM, avant de s'imposer réellement sur le web à partir de 1996 avec WebObjects, avant d'être popularisé par des frameworks comme Spring (Java), Ruby on Rails et Django. Il est de nouveau formalisé, par Martin Fowler en 2003.


## _Eléments du patron :_

### Le Modèle :

Le modèle est l'élément central des données de l'application : il stocke les informations (comme des utilisateurs ou des articles) et applique les règles de fonctionnement, on prend comme exemple qu'un stock ne peut pas être négatif. Il garantit que ces données restent cohérentes et fiables, généralement en communiquant avec une base de données, et fournit des actions pour les lire ou les modifier. 
En revanche, il ne sait jamais comment elles sont affichées à l'écran, ce qui permet de changer toute l'apparence d'un site ou d'une application sans toucher à la logique des données. 

### La vue :

La vue constitue la couche de présentation chargée de restituer visuellement les données issues du modèle et de capturer les actions de l'utilisateur (clics, saisies, sélections) pour les transmettre au contrôleur, sans intégrer de logique métier. Elle peut correspondre à une fenêtre, un écran complet ou un gabarit HTML selon l'environnement (tableau, graphique, vue partielle). Selon le contexte d'application, l'interaction entre la vue, le modèle et le contrôleur s'organise différemment  (qu'il s'agisse de composants d'interface (modulaires) ou de gabarits utilisés pour construire la réponse affichée au client), mais son utilité reste de traduire l'état de l'application en une interface exploitable, en ne gérant pas le traitement des événements.


### Le Contrôleur : 

Le contrôleur se comporte comme le régulateur entre la Vue et le Modèle : il reçoit les requêtes ou interactions de l'utilisateur, les traduit en actions et coordonne la mise à jour des données ou de l'affichage







