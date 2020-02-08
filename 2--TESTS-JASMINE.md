Dans le cadre de ce projet, il fallait ajouter tous les tests unitaires et fonctionnels pertinents possibles. L'objectif étant de solidifier le projet. 

J'ai utilisé la commande  **npm install**  pour installer tous les fichiers Jasmine.
Tous les tests de ce projet se trouvent dans le fichier suivant :  [ControllerSpec.js](https://github.com/Akita85/P8-TODO-LIST/blob/master/todo-list-app-principal%20FINAL/test/ControllerSpec.js).  

# I. Tests demandés : 

1. #L60 [Test que la View affiche les tâches au démarrage.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L60)
2. #L89 [Test que la View affiche les tâches actives quand nous sommes sur la page #/active.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L89)
3. #L109 [Test que la View affiche les tâches complètes quand nous sommes sur la page #/completed.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L109)
4. #L201 [Test dans la View que l'onglet "All" est bien surligné quand on est sur l'onglet par défaut.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L201)		
5. #L210 [Test dans la View que l'onglet "Active" est bien surligné quand l'utilisateur va sur cette page.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L210)
6. #L229 [Test le model quand on bascule tous les états des todos vers le statut completed.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L229)	
7. #L259 [Test la mise à jour de la View.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L259)
8. #L275 [Test le model lors de l'ajout d'une Todo.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L275)
9. #L322 [Test le model quand on supprime une Todo.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L322) 

# II. Tests supplémentaires : 


1. #L99 [Test que le model renvoie bien une tâche active.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L99)
2. #L119 [Test que le model renvoie bien une tâche complète.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L119)
3. #L171 [Test que le bouton ClearCompleted ne s'affiche pas dans la View quand l'utilisateur est sur l'onglet des Todos actives.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L172)
4. #L186 [Test que le bouton ClearCompleted s'affiche dans la View quand l'utilisateur est sur l'onglet Completed.](https://github.com/Akita85/P8-TODO-LIST/blob/0553e5f8319c0d582d2cec067a8b9dabc2d55d71/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L186)
5. #L219 [Test dans la View que l'onglet "Completed" est bien surligné quand l'utilisateur va sur cette page.](https://github.com/Akita85/P8-TODO-LIST/blob/49a65939c1e85ec8ca4554499f3932d85a3e29ca/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L219)
6. #L244 [Test dans le model "toggle-All" que toutes les todos passent en statut Active.](https://github.com/Akita85/P8-TODO-LIST/blob/49a65939c1e85ec8ca4554499f3932d85a3e29ca/todo-list-app-principal%20FINAL/test/ControllerSpec.js#L244)