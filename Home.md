# Consulta
## Funciones sin nombre

Se les llama "funciones sin nombre" o "funciones anónimas" porque, a diferencia de las funciones regulares que tienen un nombre definido, estas funciones no son identificadas por un nombre. En otras palabras, se definen de manera temporal y normalmente se utilizan donde se necesitan, como argumentos de otras funciones o en expresiones de orden superior.

### Pasos para crear una función sin nombre:

1. **Identifica** la función con nombre y su definición.
2. **Crea** la función anónima eliminando el nombre y transformando la definición en un literal de función.
3. **Usa** la función anónima directamente.

### Ejemplos de Conversiones

#### Función:

```scala

def factorial (n : Int ) : Int = (1 to n).product

//Funcion sin nombre:

val factorialAnonimo: Int => Int = (n: Int) => (1 to n).product

```
```scala

def suma (x: Int, y: Int): Int = x + y

//Funcion sin nombre:

val sumaAnonima = (x: Int, y: Int) => x + y

```
```scala

def cuadrado (x: Int): Int = x * x

//Funcion sin nombre:

val cuadradoAnonimo = (x: Int) => x * x

```
```scala

def sra(nombre: String): String = "Sra. " + nombre
def sr(nombre: String): String = "Sr. " + nombre

//Funcion sin nombre:

def cabecera(genero: String) = {
  val sra = (nombre: String) => "Sra. " + nombre
  val sr = (nombre: String) => "Sr. " + nombre

  if (genero.equalsIgnoreCase("F")) sra else sr
}

```
```scala

def f1(n: Int) = (1 to n).sum

// Función anónima
val f1Anonima: Int => Int = (n: Int) => (1 to n).sum