* Links, deben poder resolver links dentro de texto, ejemplo:
`@see type in http://api.jquery.com/ajax`
ya que la url mencionada no tiene anchors al punto que se pide.
* **(Solucionado desde jsdoc3)** Arreglar el algoritmo de busqueda jerarquica de metodos, ya que cuando la herencia es de 2do nivel, se esta perdiendo en que clase realmente esta definido el metodo o propiedad Ejemplo:
A -> B -> C
A.init()
en la doc de C pone
C.init  | heredado de B en el fichero A.js:30
* Encontrar alguna forma de mezclar (merge) la informacion de una propiedad o metodo heredado y sobreescrito en una clase hija. Ej, si se cambia el valor por default, o se sobreescribe un metodo que aparezca 2 veces, definido en Class Padre y Sobreescrito en Class Nieto.
* CAMBIAR YA POR EL AMOR DEL SEÑOR underscore... por algo mas eficiente.
* Refactorizar x10000
* SAMU! haz commit de los cambios que haz hecho!
* Agregar tag @throwable a metodos/funciones, simplemente establece que ese metodo puede arrojar exceptions, no que exception, ni de que tipo ni por que.
* **TO TEST:** Template Events en Namespaces (namespaces con metodos estaticos)
* Fires ascendente, si un método de una clase tiene fires, esa clase también tiene fires, explicando en que método.
* Resolver el problema de los elemento inherited que aparecen 2 veces si se documenta una sobreescritura de metodo, aparece el elemento padre y el elemento sobreescrito, deberia mostrar ambos pero jerarquizados y con una sola entrada en el summary (y que en dicha entrada diga definido en esta clase no en el padre)