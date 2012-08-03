* Links, deben poder resolver links dentro de texto, ejemplo:
`@see type in http://api.jquery.com/ajax`
ya que la url mencionada no tiene anchors al punto que se pide.
* Arreglar el algoritmo de busqueda jerarquica de metodos, ya que cuando la herencia es de 2do nivel, se esta perdiendo en que clase realmente esta definido el metodo o propiedad Ejemplo:
A -> B -> C
A.init()
en la doc de C pone
C.init  | heredado de B en el fichero A.js:30
* CAMBIAR YA POR EL AMOR DEL SEÑOR underscore... por algo mas eficiente.
* Refactorizar x10000
* SAMU! haz commit de los cambios que haz hecho!
