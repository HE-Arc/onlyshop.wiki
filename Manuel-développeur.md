# Frontend


# Backend
## Contrôleurs
Classes qui relient les modèles et les vues.

### Routes
Des routes sont mises en place afin de pouvoir accéder facilement à une des fonctions d'un contrôleur. Elles représentes les routes de l'api qui pourront être appelées par le frontend.

Il suffit d'accéder à l'URL affiché '/api/...' pour appeler la fonction souhaitée. Chacune de ces fonctions demande des paramètres différents dans le corps de la requête envoyée et renvoie un JSON avec le retour nécessaire. Il est nécessaire de se connecter pour pouvoir accéder aux autres pages.

### Classe "Controller"
Fichier généré par défaut par Laravel, tous les autres contrôleurs vont hériter de cette classe.

### Classe "BaseController"
Une classe avec les implémentations minimales pour renvoyer des réponses ou des erreurs JSON.

### Classe "UserController"
Cette classe reste présente car certaines choses justifieraient son implémentation, son ancien contenu a été modifié et est passé dans la classe "AuthentificationController"

### Classe "AuthentificationController"
Cette classe implémente les fonctionnalités de création de compte, connexion et déconnexion.

### Classe "ShopCartController"
Cette classe possède trois fonctionnalités permettant d'ajouter un nouveau shopcart dans la base de données, de récupérer le shopcart d'un utilisateur et d'ajouter un item à un shopcart.

### Classe "ItemController"
Cette classe est certainement la plus complète des contrôleurs du projet. Elle comporte plusieurs fonctionnalités : 
* Récupération de tous les items dans la base, cette fonctionnalité est appelée lors de l'appel de la page principale du site;
* Ajouter un nouvel Item dans la base de données;
* Récupération d'un item;
* Récupération d'un item et application des modifications;
* Suppression d'un item dans la base de données;
* Récupération de tous les items d'un utilisateur.

### Classe "ImageController"
Cette classe implémente trois fonctionnalités qui permettent d'ajouter une nouvelle image dans la base de données, de supprimer une image dans la base de données ainsi que de récupérer tous les items d'un item. En réalité lorsqu'on parle de stockage d'images dans la base de données, on parle ici de son chemin sur le serveur. Lorsque l'utilisateur choisit un fichier à ajouter, il est localement sauvegardé sur le serveur et le chemin de cette image est gardée dans la base.


## Modèles
Classes permettant de mettre en place la base de données, de la remplir ainsi que de l'utiliser.

La base de données contient 5 tables mais seulement 4 classes, pourtant chaque table représente une classe dans le code. Cela s'explique par le fait que l'ont ait une relation plusieurs à plusieurs dans notre base de données, cette relation nécessite une table intermédiaire qui est intrinsèquement gérée par Laravel à condition qu'on lui fasse comprendre qu'une table intermédiaire est nécessaire. 

### Classe "Image"
Cette classe a un id comme clé primaire, elle possède également l'id d'un item et un chemin d'accès comme attributs. Elle est liée à la table Items.

### Classe "Item"
Cette classe a un id comme clé primaire, elle possède également un nom, l'id d'un utilisateur, une description et un prix comme attributs. Elle peut posséder plusieurs images et peut être liée à plusieurs shopcarts.

### Classe "ShopCart"
Cette classe a un id comme clé primaire et l'id d'un utilisateur comme attribut. Elle est liée à la table Users et peut être liée à plusieurs items.

### Classe "User"
Cette classe a un id comme clé primaire, elle possède également un prénom, un nom, un email et un mot de passe comme attributs. Elle est liée à la table Shopcarts. 

### Table intermédiaire
Il s'agit d'une table dans la base de données mais elle n'est pas représentée par une classe car Laravel comprend que lors d'une relation plusieurs à plusieurs (Shopcarts et Items), une table intermédiaire est requise. Il est alors possible d'attacher un item à un shopcart ainsi que de le détacher. Ce qui crée automatiquement le champ dans la base de données.

### Classes de migration
Chaque table est générée grâce au principe de migration de Laravel. Ces migrations permettent de générer les tables de la base de données ainsi que de les préremplir. Elle peut également les détruire ou les modifier. Une table correspond à un modèle. Les seeders permettent de rapidement peupler les tables de la base de données.

### Classes de ressources
Ces classes permettent d'avoir une "interface" entre les modèles Eloquent et les réponses JSON.