
## I. Correction des BUGS

### 1) Faute de frappe dans le fichier controller.js

Il était impossible d'ajouter une nouvelle tâche dans notre Todo List.
Cela été dû à une faute de frappe dans la méthode : **Controller.prototype.addItem**
***

`Controller.prototype.adddItem = function (title) {` est modifié comme ceci : 
`Controller.prototype.addItem = function (title) {`

### 2) Correction méthode de génération des ID dans store.js
Initialement, la méthode employée pour générer les ID pouvait introduire un conflit éventuel entre deux IDs identiques.
La correction a été effectuée dans la méthode **Store.prototype.save**.
> La méthode Date.now() me semble ici toute indiquée. La fonction retourne un chiffre unique correspondant au nombre de millisecondes écoulées depuis le 1er Janvier 1970 00:00:00. Cela à deux avantages, le premier étant que cela génère un identifiant unique au millième de seconde près et cela évite de créer une nouvelle boucle dans le code.

`Store.prototype.save = function (updateData, callback, id) {
		var data = JSON.parse(localStorage[this._dbName]);
		var todos = data.todos;

		callback = callback || function () {};

		/* Si un ID a été donné, trouve l’élément et met à jour chaque propriété
		 */
		if (id) {
			for (var i = 0; i < todos.length; i++) {
				if (todos[i].id === id) {
					for (var key in updateData) {
						todos[i][key] = updateData[key];
					}
					break;
				}
			}
			localStorage[this._dbName] = JSON.stringify(data);
			callback.call(this, todos);
		} else {
			
			/** 
			 * Génère et assigne un ID unique
			 * @see https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/Date/now 
		 	*/
			updateData.id = Date.now();
			todos.push(updateData);
			localStorage[this._dbName] = JSON.stringify(data);
			callback.call(this, [updateData]);
		}
	};`

### 3) Problème affichage Checkbox dans Google Chrome

En reprenant le projet, en l'ouvrant dans Safari, les checkbox s'affichaient correctement alors que dans google Chrome elles n'apparaissaient pas. 
> Il a fallut modifier le fichier index.css du dossier todomvc-app-css en mettant à jour les url des background-images des selecteurs **.todo-list li .toggle + label** et **.todo-list li .toggle:checked + label**.

### 4) Erreur 404 - Favicon
Dans la console de déboggage il y avait un message d'erreur qui concernait l'absence d'un Favicon.
L'image du favicon a été ajoutée au projet et dans le code du fichier index.html.

`<link rel="icon" href="fevicon.png" type="image/png">`

### 5) Mention des ID des Todos supprimées dans console
Il y avait une boucle forEach, qui contenait un console.log demandant l'affichage des ID des Todos supprimées. Une fois l'application opérationnelle, ce message n'était plus nécessaire. La boucle a été supprimée ainsi que le console.log en question.

Fichier concerné : controller.js

Fonction : Controller.prototype.removeItem

## II. Améliorations

### 1) Bouton ClearCompleted

Il me semblait peu opportun, voir même source de problèmes, d'afficher le bouton ClearCompleted, lorsque l'utilisateur se trouve sur la page des Todos actives, sans visibilité sur les tâches complètes qu'il pourrait d'un clic effacer.

Ajout d'un paramètre (activeRoute) dans la fonction concernée et d'une condition dans le **self.view.rendern -'clearCompletedButton'** : activeRoute != "Active"

Fichier concerné : Controller.js

Fonction : Controller.prototype._updateCount

`Controller.prototype._updateCount = function (activeRoute) {
		var self = this;
		self.model.getCount(function (todos) {
			self.view.render('updateElementCount', todos.active);
			self.view.render('clearCompletedButton', {
				completed: todos.completed,
				visible: todos.completed > 0 &&
				activeRoute != "Active"
			});`

### 2) Méthode pour retirer les espaces blancs en début et fin de chaîne

Afin de retirer les blancs en début et fin de chaîne une fois la modification du contenu d'une todo effectuée, il y avait deux boucles While qui entraient en jeu. Elles ont été remplacées par `title.trim()` - [String.prototype.trim()](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Objets_globaux/String/trim)

Fichier concerné : controller.js

Fonction : Controller.prototype.editItemSave

### 3) Améliorations code fichier HTML

a) ligne 7-8 : ajout de méta données "description". Cette balise est importante en SEO.

`<meta name="description" content="Application Todo-List, Todos, pour mieux vous organiser">`

b) ligne 20 : Il manquait l'ID à l'élément input du toggle-all, permettant de faire le lien avec le label  [(input et label)](https://developer.mozilla.org/fr/docs/Web/HTML/Element/label).

`<input class="toggle-all" id="toggle-all" type="checkbox">
<label for="toggle-all">Mark all as complete</label>`

### 4) Améliorations code fichier CSS

Fichier concerné : index.CSS

a) Le sélecteur CSS **.todo-list li .toggle** était appelé une deuxième fois pour indiquer l'opacité. J'ai tout regroupé dans un seul.

`.todo-list li .toggle {`
	`text-align: center;`
	`width: 40px;`
	`/* auto, since non-WebKit browsers doesn't support input styling */`
	`height: auto;`
	`position: absolute;`
	`top: 0;`
	`bottom: 0;`
	`margin: auto 0;`
	`border: none; /* Mobile Safari */`
	`-webkit-appearance: none;`
	`appearance: none;`
	`opacity: 0;`
`}`

b) Dans le selecteur **.new-todo, .edit** la propriété Border était chargée 2 fois avec 2 valeurs différentes. J'ai modifié cela également (cf. ligne 86-104).

### 4) Amélioration du contraste

J'ai modifié les propriétés couleurs du **titre h1** et du **footer (.info)** de notre application dans le fichier index.css afin que ces éléments soient davantage visibles. 




