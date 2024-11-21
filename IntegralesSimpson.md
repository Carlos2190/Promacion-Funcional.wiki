# Programación Funcional y Reactiva

**Objetivos**

-Aplicar los conocimientos sobre funciones de orden superior

-Enviar una función como parámetro

## Descripción

La regla de Simpson 1/3 es un método de integración numérica que aproxima el valor de una integral definida utilizando una parábola para aproximar la función en un intervalo dado.  Requiere tres puntos igualmente espaciados: el límite inferior del intervalo, el límite superior y el punto medio.

La fórmula para la regla de Simpson 1/3 es:

∫ab f(x) dx ≈ (b - a)/6 * [f(a) + 4f((a+b)/2) + f(b)]

Donde:

a es el límite inferior de integración

b es el límite superior de integración

(a+b)/2 es el punto medio

## Función Simpson 1/ 3
```scala

  def integrarSimpson(f: Double => Double, a: Double, b: Double): Double = {
    ((b - a) / 6) * (f(a) + 4 * f((a + b) / 2) + f(b))
  }
```

### ¿El tipo de dato que devolverá la función integrarSimpson?

La función integrarSimpson devolverá un valor de tipo Double.  Esto se especifica al final de la definición de la función: : Double

### ¿Cuáles son los parámetros que recibe la función? 

La función integrarSimpson recibe tres parámetros:

f: Una función anónima de tipo Double => Double. Esta función representa la función matemática que se integrará. Toma un argumento de tipo Double y retorna un Double.

a: Un valor de tipo Double que representa el límite inferior del intervalo de integración.

b: Un valor de tipo Double que representa el límite superior del intervalo de integración.
