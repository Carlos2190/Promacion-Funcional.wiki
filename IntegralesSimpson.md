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

La función integrarSimpson devolverá un valor de tipo Double

Esto se especifica al final de la definición de la función: : Double

### ¿Cuáles son los parámetros que recibe la función? 

La función integrarSimpson recibe tres parámetros:

f: Una función anónima de tipo Double => Double. Esta función representa la función matemática que se integrará. Toma un argumento de tipo Double y retorna un Double.

a: Un valor de tipo Double que representa el límite inferior del intervalo de integración.

b: Un valor de tipo Double que representa el límite superior del intervalo de integración.

### Codigo en Scala

```scala
object IntegralesSimpson {

  // Función de integración usando el método de Simpson
  def integrarSimpson(f: Double => Double, a: Double, b: Double): Double = {
    ((b - a) / 6) * (f(a) + 4 * f((a + b) / 2) + f(b))
  }

  //Calculo del error
  def calcularError(valorEsperado: Double, valorObtenido: Double): Double = {
    (valorEsperado - valorObtenido)
  }

  def main(args: Array[String]): Unit = {

    //Valores Esperados
    val valorEsperado1 = 7.33// ∫₃⁵ (-x² + 8x - 12)dx
    val valorEsperado2 = 8// ∫₀² 3x²dx
    val valorEsperado3 = 3.333// ∫₋₁¹ (x + 2x² - x³ + 5x⁴)dx
    val valorEsperado4 = 1.09861 // ∫₁² (2x + 1)/(x² + x)dx
    val valorEsperado5 = 1.71828 // ∫₀¹ eˣdx
    val valorEsperado6 = 0.828427 // ∫₂³ 1/√(x - 1)dx
    val valorEsperado7 = 0.785398 // ∫₀¹ 1/(1 + x²)dx

    // Función
    def f1(x: Double): Double = -math.pow(x, 2) + 8 * x - 12
    // Límites de integración
    val b1 = 5
    val a1 = 3


    val resultado1 = integrarSimpson(f1, a1, b1)
    val error1 = calcularError(valorEsperado1, resultado1)
    println(s"Integral 1: $resultado1, Error: $error1")

    //------------------------------------------------------------------

    // Función 2
    def f2(x: Double): Double = 3* math.pow(x, 2)

    // Límites de integración
    val b2 = 2
    val a2 = 0


    val resultado2 = integrarSimpson(f2, a2, b2)
    val error2 = calcularError(valorEsperado2, resultado2)
    println(s"Integral 2: $resultado2, Error: $error2")

    //------------------------------------------------------------------

    // Función 3
    def f3(x: Double): Double = x + (2* math.pow(x, 2)) - math.pow(x, 3) + (5 * math.pow(x, 4))

    // Límites de integración
    val b3 = 1
    val a3 = -1


    val resultado3 = integrarSimpson(f3, a3, b3)
    val error3 = calcularError(valorEsperado3, resultado3)
    println(s"Integral 3: $resultado3, Error: $error3")

    //------------------------------------------------------------------

    // Función 4
    def f4(x: Double): Double = ((2 * x) + 1) / (math.pow(x, 2) + x)

    // Límites de integración
    val b4 = 2
    val a4 = 1


    val resultado4 = integrarSimpson(f4, a4, b4)
    val error4 = calcularError(valorEsperado4, resultado4)
    println(s"Integral 4: $resultado4, Error: $error4")

    //------------------------------------------------------------------

    // Función 5
    def f5(x: Double): Double =  math.pow(2.71828 , x)

    // Límites de integración
    val b5 = 1
    val a5 = 0


    val resultado5 = integrarSimpson(f5, a5, b5)
    val error5 = calcularError(valorEsperado5, resultado5)
    println(s"Integral 5: $resultado5, Error: $error5")

    //------------------------------------------------------------------

    // Función 6
    def f6(x: Double): Double = 1/ math.sqrt(x - 1)

    // Límites de integración
    val b6 = 3
    val a6 = 2


    val resultado6 = integrarSimpson(f6, a6, b6)
    val error6 = calcularError(valorEsperado6, resultado6)
    println(s"Integral 6: $resultado6, Error: $error6")

    //------------------------------------------------------------------

    // Función 7
    def f7(x: Double): Double = 1 / (1 + math.pow(x,2))

    // Límites de integración
    val b7 = 1
    val a7 = 0


    val resultado7 = integrarSimpson(f7, a7, b7)
    val error7 = calcularError(valorEsperado7, resultado7)
    println(s"Integral 7: $resultado7, Error: $error7")

    //------------------------------------------------------------------
  }
}
```
![Descripción de la imagen](https://github.com/Carlos2190/Promacion-Funcional/blob/main/Captura%20de%20pantalla%202024-11-20%20223457.png)

