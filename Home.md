##Consulta
##Funciones sin nombre


Se les llama "funciones sin nombre" o "funciones anónimas" porque, a diferencia de las funciones regulares que tienen un nombre definido, estas funciones no son identificadas por un nombre. En otras palabras, se definen de manera temporal y normalmente se utilizan donde se necesitan, como argumentos de otras funciones o en expresiones de orden superior.

##Que pasos seguir para hacer un función sin nombre :

•	Identifica la función con nombre y su definición.
•	Crea la función anónima eliminando el nombre y transformando la definición en un literal de función.
•	Usa la función anónima directamente.


Función: 
def suma (x: Int, y: Int): Int = x + y
Convertida en función anónima: 
val sumaAnonima = (x: Int, y: Int) => x + y

Función: 
def cuadrado (x: Int): Int = x * x
Convertida en función anónima: 
val cuadradoAnonimo = (x: Int) => x * x

Función: 
def factorial (n : Int ) : Int = (1 to n).product
Convertida en función anónima: 
val factorialAnonimo: Int => Int = (n: Int) => (1 to n).product



