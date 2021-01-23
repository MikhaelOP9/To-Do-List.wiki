Vous trouverez ci-dessous l'arborescence des principaux fichiers de l'application suivie de leur description détaillée.
```
📄 index.html

📁 js
↳ 📄 helpers.js
↳ 📄 app.js
↳ 📄 store.js
↳ 📄 model.js
↳ 📄 template.js
↳ 📄 view.js
↳ 📄 controller.js

📁 node_modules

📁 test
↳ 📄 ControllerSpec.js
↳ 📄 SpecRunner.html
```


## index.html :
Fichier HTML structurant l'affichage de l'application et importe les fichiers JS.
## js :
Dossier Core contenant tous les fichiers JS utilisés pour le bon fonctionnement de l'application.
### helper.js :
Helper est un framework maison, plus léger qu'un framework complet (comme JQuery) car il ne contient que les fonctions utiles pour l'application. Il est important de le connaître pour comprendre les autres fichiers JS.

### app.js :
Ce fichier initialise l'application, avec son store, model, template, view & controller. 
Il met à jour la vue au chargement de la page ou dans l'URL modifiée avec $on défini sur helper.js.

### store.js :
Store comme son nom le suggère crée un stockage local si aucun stockage n'a été créé auparavant. 
Il utilise des paramètres de nom et de rappel pour s'exécuter. 
Ce constructeur n'est utilisé que sur model.js, il apporte plusieurs méthodes.

### model.js :
Ce fichier initialise le modèle, il récupère le store et gère les données. il utilise le stockage pour l'exécuter. 
Ce constructeur n'est utilisé que sur controller.js.

### template.js :
Template est le gestionnaire de code HTML. il utilise certaines fonctions pour capturer le HTML échappé. 
Ce constructeur n'est utilisé que sur view.js

### view.js :
Ce fichier s'occupera de l'affichage. Il récupérera le template ainsi que les différents éléments du DOM avec les qs et qsa de helper.js. Il n'est utilisé que sur controller.js avec model.js. Il possède deux méthodes principales View.prototype.render et View.prototype.vind qui utilisent les autres méthodes présentes dans ce fichier et les méthodes template.js

### controller.js :
Le contrôleur effectue le lien entre la base de données avec model.js et l'affichage avec view.js. Au début de ce fichier, des événements sont donnés aux éléments du DOM pour utiliser les méthodes.

## node_modules :
Contient le framework de test Jasmine et ses dépendances.

## test :
Contient les tests Jasmine.
### ControllerSpec.js :
Ce fichier contient les tests Jasmine pour chaque méthode que nous utilisons dans les autres fichiers.
### SpecRunner.html :
C'est le résultat html des tests Jasmine.