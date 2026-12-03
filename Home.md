# **Patron de conception MVC** - Modèle-Vue-Contrôleur *(Model-View-Controller)* 



Le Modèle-Vue-Controleur (MVC) est un modèle de conception souvent utilisé pour la conception d'interfaces utilisateur, notamment dans le développement de pages web.

Il sert à diviser la logique du code en trois parties reliées entre elles.

Celles-ci sont :
- le **_modèle_**, qui est la representation interne des informations. 
- la **_vue_**, qui permet aux utilisateurs de visualiser les informations.
- le **_contrôleur_**, qui gère le lien entre les deux précédentes


## **_Un peu d'histoire :_**

Créé en 1979 par **Trygve Reenskaug** au Xerox Palo Alto Research Center, pour Smalltalk-79 (_voir langage small talk_) afin de structurer des interfaces gérant de grands jeux de données, le patron MVC a introduit la séparation des responsabilités logicielles entre le modèle (données), la vue (affichage) et le contrôleur (gestion des entrées). D'abord pensé avec 4 parties (model, view, thing, editor), il est formalisé en MVC dans Smalltalk-80 puis réinterprété en 1988 par deux anciens employés de PARC, notamment au niveau de la vue et du contrôleur. Il en découle plusieurs variantes comme **HMVC, MVP ou MVVM**, avant de s'imposer réellement sur le web à partir de 1996 avec WebObjects, avant d'être popularisé par des frameworks comme Spring (Java), Ruby on Rails et Django (il existe de nombreux frameworks, pour plusieurs langages assez différents). Il est de nouveau formalisé, par Martin Fowler en 2003.


## _Eléments du patron et leur rôle:_
![schema elements](schema3.png "Schéma des éléments")

### Le Modèle :

Le modèle est **l'élément central** des données de l'application : il stocke les informations (comme des utilisateurs ou des articles) et applique les règles de fonctionnement (on prend comme exemple qu'un stock ne peut pas être négatif). 

Il garantit que ces données restent cohérentes et fiables, généralement en communiquant avec une base de données, et fournit des actions pour les lire ou les modifier. 


En revanche, il ne sait jamais comment elles sont affichées à l'écran, ce qui permet de changer toute l'apparence d'un site ou d'une application sans toucher à la logique des données.

_Dans l'exemple de code ici, le modèle centralise l'accès et la manipulation des données (différentes requêtes ou mises à jour), sans contenir de balisage HTML ni de logique d'affichage_

```php

$m = Model::getModel();
$res = $m->getData(); // ou tout autre méthode de Model
```

### La Vue :

La vue constitue la **couche de présentation** chargée de restituer visuellement les données issues du modèle et de capturer les actions de l'utilisateur (clics, saisies, sélections) pour les transmettre au contrôleur, sans intégrer de logique métier. 

Elle peut correspondre à une fenêtre, un écran complet ou un gabarit HTML selon l'environnement (tableau, graphique, vue partielle). 

Selon le contexte d'application, l'interaction entre la vue, le modèle et le contrôleur s'organise différemment  (qu'il s'agisse de composants d'interface (modulaires) ou de gabarits utilisés pour construire la réponse affichée au client), mais son utilité reste de traduire l'état de l'application en une interface exploitable, en ne gérant pas le traitement des événements.

_Le code ci-dessous montre une vue orientée affichage : elle reçoit les données qui ont été récupérées, se concentre sur la structure visuelle (HTML et affichages simples) et protège les données affichées._

```php

<!DOCTYPE html>
<html>
<head>
    <title>Les Simpsons</title>
</head>
<body>
    <main>
        <h1>Liste des personnages des Simpsons</h1>
        <ul>
            <?php foreach ($personnages as $p): ?>
                <li><?= $p['Nom'] ?> <?= $p['Prenom'] ?></li>
            <?php endforeach ?>
        </ul>
    </main>
</body>
</html>
```



### Le Contrôleur : 

Le contrôleur se comporte comme **le régulateur** entre la vue et le modèle : il intercepte les entrées ou requêtes de l'utilisateur, les interprète et les convertit en commandes appropriées pour faire évoluer l'état de l'application ou l'affichage. 

Lorsqu'une action implique une modification des données (comme par exemple une mise à jour de stock), il demande au modèle d'appliquer le changement qui permet la mise à jour de la vue ; lorsqu'elle concerne uniquement la présentation (comme changer l'ordre d'affichage), il agit directement sur la vue sans altérer les données métier. 

Plutôt que de concentrer toutes les règles métier ou d'accumuler un lourd aiguillage d'événements dans un objet unique, le contrôleur est avant tout un élément, un composant de liaison et d'orchestration, afin de maintenir un découplage clair entre les données et l'interface. Il est d'ailleurs souvent découpé en plusieurs contrôleurs ou actions spécialisées, voire matérialisé par des points d'entrée ou gestionnaires de requêtes selon les frameworks.

_Ce code montre comment un contrôleur lit les paramètres reçus, déclenche l'action adaptée sur le modèle puis transmet les données à la vue pour générer le rendu._

```php

abstract class Controller {
    // Force les classes filles à définir cette méthode
    abstract public function action_default();

    public function __construct() {
        if (isset($_GET['action']) and method_exists($this, "action_" . $_GET["action"])) {
            $action = "action_" . $_GET["action"];
            $this->$action();
        } else {
            $this->action_default();
        }
    }

    protected function render($vue, $data = []) {
        extract($data);
        $file_name = "Views/view_" . $vue . ".php";
        if (file_exists($file_name)) {
            require $file_name;
        } else {
            $this->action_error("La vue n'existe pas !");
        }
        die();
    }
}
```


_Exemple d'action dans un contrôleur enfant :_

```php

public function action_all() {
    $m = Model::getModel();
    $data = [
        "personnages" => $m->getAll()
    ];
    $this->render("all", $data);
}
```



## _Interactions entre les éléments:_

![schema liens](schema2.png "Schéma des interactions")

Un cycle d'interaction suit donc ce mouvement : l'utilisateur agit sur l'interface, le contrôleur reçoit l'action (avec une éventuelle validation) et met à jour le modèle, puis la vue montre les données du modèle dans le format attendu. 

Comme le MVC exprime un principe adaptable plutôt qu'une règle figée, cet enchaînement peut varier d'une implémentation à l'autre et les conceptions particulières peuvent différer considérablement de la forme que l'on vient d'observer.

![schema routeur](schema4.png "Schéma requête avec routeur")

_Cet exemple de code illustre ce déroulement d'une requête web, avec un point d'entrée (le routeur) qui oriente la demande vers le bon contrôleur, lequel coordonne le modèle et la vue._



```php
require_once "Utils/functions.php";
require_once "Models/Model.php";
require_once "Controllers/Controller.php";

$controllers = ["home", "list"]; // Liste des contrôleurs
$controller_default = "home"; // Nom du contrôleur par défaut

if (isset($_GET['controller']) and in_array($_GET['controller'], $controllers)) {
    $nom_controller = $_GET['controller'];
} else {
    $nom_controller = $controller_default;
}

$nom_classe = 'Controller_' . $nom_controller;
$nom_fichier = 'Controllers/' . $nom_classe . '.php';

if (is_readable($nom_fichier)) {
    require_once $nom_fichier;
    new $nom_classe();
} else {
    die("Error 404: not found!");
}
```


**En séparant les données, l'affichage et la coordination, le MVC rend le code plus facile à maintenir et à faire évoluer tout en restant adaptable pour chaque projet. L'avantage apporté par ce modèle est donc la clarté de l'architecture qu'il impose**



# Sources : 

**_L'intégralité des informations ci-dessus sont tirées des sources mentionées ici :_**

- https://perso.telecom-paristech.fr/hudry/coursJava/interSwing/boutons5.html
- https://lipn.univ-paris13.fr/~lacroix/teaching/R301/m3104_chapitre3.pdf
- https://foad.ensicaen.fr/pluginfile.php/1214/course/section/635/gui-patterns.pdf
- https://www.irif.fr/~carton/Enseignement/InterfacesGraphiques/Cours/Swing/mvc.html
- https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller



