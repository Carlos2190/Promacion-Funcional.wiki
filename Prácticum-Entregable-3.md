# Programación Funcional y Reactiva

**Análisis Exploratorio de Datos**

**Numericos : max,avg,min,stdDev, mode**


Codigo:

```scala
package ec.edu.utpl.prencencial.computacion.pfr.integrador
import com.github.tototoshi.csv.DefaultCSVFormat
import com.github.tototoshi.csv.*
import java.io.File

object Proyecto {

  @main
  def genereted(): Unit = {
    implicit object CSVFormat extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\pi_movies_complete.csv"
    val reader: CSVReader = CSVReader.open(new File(filePath))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    println("                         PRESUPUESTO")
    //Presupuesto Pelicula
    val budgets: List[Long] = dataMap
      .flatMap(row =>
        row.get("budget") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toLong).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(budgets))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(budgets))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(budgets))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(budgets))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(budgets))
    

    println("                         GANANCIA/INGRESOS")
    //Ganancia Pelicula
    val revenue : List[Long] = dataMap
      .flatMap(row =>
        row.get("revenue") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toLong).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(revenue ))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(revenue ))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(revenue ))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(revenue ))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(revenue ))


    println("                         DURACION PELICULA")
    //Duracion Pelicula
    val runtime: List[Long] = dataMap
      .flatMap(row =>
        row.get("runtime") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toLong).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(runtime))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(runtime))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(runtime))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(runtime))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(runtime))

    println("                         PROMEDIO VOTOS PELICULA")
    //Promedio Votos Pelicula
    val vote_average : List[Long] = dataMap
      .flatMap(row =>
        row.get("vote_average") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toLong).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(vote_average))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(vote_average))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(vote_average))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(vote_average))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(vote_average))

    println("                         RECUENTO VOTOS PELICULA")
    //Recuento Votos Pelicula
    val vote_count: List[Long] = dataMap
      .flatMap(row =>
        row.get("vote_average") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toLong).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(vote_count))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(vote_count))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(vote_count))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(vote_count))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(vote_count))


  }

  //Promedio
  def avgB(lista: List[Long]): Double = {
    val sumCount: (Double, Int) = lista.filter(_ > 0).foldLeft((0.0, 0)) { (t2, currVal) =>
      (t2._1 + currVal.toDouble, t2._2 + 1)
    }
    sumCount._1 / sumCount._2
  }

  //Moda
  def calcularModa(datos: List[Long]): List[Int] = {

    val frecuencias = datos.filter(_ > 0).groupBy(identity).map { case (k, v) => (k, v.size) }
    val maxFrecuencia = frecuencias.values.max
    frecuencias.filter(_._2 == maxFrecuencia).keys.map(_.toInt).toList
  }

  //Desviacion Estandar
  def desviacionEstandar(datos: List[Long]): Double = {
    val sumCount = datos.filter(_ > 0).foldLeft((0.0, 0)) { (t2, currVal) =>
      (t2._1 + currVal.toDouble, t2._2 + 1)
    }
    val media = sumCount._1 / sumCount._2
    val d = datos.map(_.toDouble).map(x => math.pow(x - media, 2)).sum / (sumCount._2 - 1)
    math.sqrt(d)
  }

  //Maximo
  def maxA(datos: List[Long]): Int = {
    datos.max.toInt
  }

  //Minimo
  def minA(datos: List[Long]): Int = {
    datos.min.toInt
  }

}

```

**Análisis Exploratorio de Datos**

**String y Boolean : Conteo Frecuencias**

Codigo:

```scala

package ec.edu.utpl.prencencial.computacion.pfr.integrador
import com.github.tototoshi.csv.DefaultCSVFormat
import com.github.tototoshi.csv.*
import java.io.File

object Proyecto_1 {

  @main
  def genereted_1(): Unit = {
    implicit object CSVFormat extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\pi_movies_complete.csv"
    val reader: CSVReader = CSVReader.open(new File(filePath))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()


    println("                         Adulto")
    //Indica si es para Adulto
    val listAdult: List[String] = dataMap
      .flatMap(row => row.get("adult"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(listAdult))

    println("                         Pagina Web")
    //URL Pagina Web
    val listhomepage : List[String] = dataMap
      .flatMap(row => row.get("homepage"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(listhomepage))

    println("                         Identificador Pelicula")
    //Identificador Pelicula
    val listimdb_id : List[String] = dataMap
      .flatMap(row => row.get("imdb_id"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(listimdb_id))

    println("                         Lenguaje Original")
    //Lenguaje Original
    val list_original_language : List[String] = dataMap
      .flatMap(row => row.get("original_language"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_original_language))

    println("                         Titulo Original")
    //Titulo Original
    val list_original_title : List[String] = dataMap
      .flatMap(row => row.get("original_title"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_original_title))

    println("                         Resumen Pelicula")
    //Resumen Pelicula
    val list_overview : List[String] = dataMap
      .flatMap(row => row.get("overview"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_overview))
    
    println("                         Estado de la pelicula")
    //Estado de la pelicula
    val list_status : List[String] = dataMap
      .flatMap(row => row.get("status"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_status))

    println("                         Slogan de la película  ")
    //Slogan de la película
    val list_tagline : List[String] = dataMap
      .flatMap(row => row.get("tagline"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_tagline))

    println("                         Título de la película  ")
    //Título de la película
    val list_title : List[String] = dataMap
      .flatMap(row => row.get("title"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_title))

    println("                         Video Pelicula")
    //Video Pelicula
    val list_video : List[String] = dataMap
      .flatMap(row => row.get("video"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_video))

    println("                         Palabras claves asociados a la película  ")
    // Palabras claves asociados a la película
    val list_keywords : List[String] = dataMap
      .flatMap(row => row.get("keywords"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_keywords))


  }

  //Conteo de Frecuencias
  def contarFrecuencias(datos: List[String]): Map[String, Int] = {
    datos
      .groupBy(identity)
      .map(entry => (entry._1, entry._2.length))
  }


}

```





