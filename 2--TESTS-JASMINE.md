Dans le cadre de ce projet, il fallait ajouter tous les tests unitaires et fonctionnels pertinents possibles. L'objectif étant de solidifier le projet. 

J'ai utilisé la commande  **npm install**  pour installer tous les fichiers Jasmine.
Tous les tests de ce projet se trouvent dans le fichier suivant :  [ControllerSpec.js](https://github.com/Akita85/P8-TODO-LIST/blob/master/todo-list-app-principal%20FINAL/test/ControllerSpec.js).  

# I. Tests demandés : 

1. #60 [Test que la View affiche les tâches au démarrage](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L60)
2. #89 [Test que la View affiche les tâches actives quand nous sommes sur la page #/active.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L89)
3. #109 [Test que la View affiche les tâches complètes quand nous sommes sur la page #/completed](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L109)
4. #201 [Test dans la View que l'onglet "All" est bien surligné quand on est sur l'onglet par défaut](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L201)		
5. #210 [Test dans la View que l'onglet "Active" est bien surligné quand l'utilisateur va sur cette page](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L210)
6. #229 [Test le model quand on bascule tous les états des todos vers le statut completed](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L229)	
7. #259	[Test la mise à jour de la View](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L259)
8. #275 [Test le model lors de l'ajout d'une Todo](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L275)
9. #322 [Test le model quand on supprime une Todo](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L322) 

# II. Tests supplémentaires : 


it('should show completed entries to the model', function () {
			// ADD TEST : MODEL
			var todo = {title: 'my todo', completed: true};
			setUpModel([todo]);
		
			subject.setView('#/completed');
			// Vérifie que le Model renvoie bien une Todo ayant un filtre completed : True. Donc une Todo déclarée complète.
			expect(model.read).toHaveBeenCalledWith({completed: true}, jasmine.any(Function));
		});
	});

it('should show active entries to the model', function () {
			// ADD TEST : MODEL
			var todo = {title: 'my todo', completed: false};
			setUpModel([todo]);
		
			subject.setView('#/active');
			// Vérifie que le Model renvoie bien une Todo ayant un filtre completed : False. Donc une Todo toujours active.
			expect(model.read).toHaveBeenCalledWith({completed: false}, jasmine.any(Function));
		});

it('Should not show the "clear completed" button when switching to active view', function () {
		//ADD TEST
		var todo = {id: 42, title: 'my todo', completed: true};
		setUpModel([todo]);

		// Simulation du passage sur la page active suite action utilisateur
		subject.setView('#/active');
		// Vérifie que le bouton clearCompleted est bien en "visible: false" et donc ne s'affiche pas. 
		expect(view.render).toHaveBeenCalledWith('clearCompletedButton', {
			completed: 1,
			visible: false
		});
	});

	it('Should show "clear completed" button when switching to completed view', function () {
		//ADD TEST
		var todo = {id: 42, title: 'my todo', completed: true};
		setUpModel([todo]);

		// Simulation du passage sur la page completed suite action utilisateur
		subject.setView('#/completed');

		// Vérifie que le bouton clearCompleted est bien en "visible: true" et donc qu'il s'affiche bien. 
		expect(view.render).toHaveBeenCalledWith('clearCompletedButton', {
			completed: 1,
			visible: true
		});
	});

it('should highlight "Completed" filter when switching to active view', function () {
		// ADD TEST
		setUpModel([]);

		subject.setView('#/completed');
		// Vérifie que le filtre Completed est surligné quand l'utilisateur est sur la View - page Completed.
		expect(view.render).toHaveBeenCalledWith('setFilter', 'completed');
	});


it('should toggle all todos to active', function () {
			// ADD TEST
			var todos = [{id: 21, title: 'my todo', completed: true}, {id: 42, title: 'my todo 2', completed: true}] ;
			setUpModel(todos);
			subject.setView('');
			
			 // Vérifie que l'utilisateur passe les deux todos en statut active
			view.trigger('toggleAll', {completed: false});
			
			// Vérifie que le model met à jour la todo 21 puis le 42 en completed: false suite à l'action de l'utilisateur
			expect(model.update).toHaveBeenCalledWith(21, {completed: false}, jasmine.any(Function));
			expect(model.update).toHaveBeenCalledWith(42, {completed: false}, jasmine.any(Function));
			
		});