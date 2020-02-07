# Correction des Bugs et Amélioration

## I. Correction des BUGS

### 1) Faute de frappe dans le fichier controller.js

Il était impossible d'ajouter une nouvelle tâche dans notre Todo List.
Cela été dû à une faute de frappe dans la méthode : **Controller.prototype.addItem**
***

`Controller.prototype.adddItem = function (title) {` est modifié comme ci-dessous
`Controller.prototype.addItem = function (title) {`
