# Programación Funcional y Reactiva

**Análisis Exploratorio de Datos**

**Numericos : max,avg,min,stdDev, mode**


Codigo:

```scala
package ec.edu.utpl.prencencial.computacion.pfr.integrador
import com.github.tototoshi.csv.DefaultCSVFormat
import com.github.tototoshi.csv.*

import java.io.File
object Proyecto_INT_DOUBLE {

  @main
  def genereted_1(): Unit = {
    implicit object CSVFormat extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\pi_movies_complete.csv"
    val reader: CSVReader = CSVReader.open(new File(filePath))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    //////////////////////////////////////////////////////////////////////////
    println("1                         PRESUPUESTO")
    //Presupuesto Pelicula
    val budgets: List[Double] = dataMap
      .flatMap(row =>
        row.get("budget") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toDouble).toOption)) // List[Option(Long)]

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
    
    //////////////////////////////////////////////////////////////////////////
    println("2                         Popularidad")
    //Popularidad
    val popularity: List[Double] = dataMap
      .flatMap(row =>
        row.get("popularity") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toDouble).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(popularity))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(popularity))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(popularity))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(popularity))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(popularity))

    //////////////////////////////////////////////////////////////////////////
    println("3                         GANANCIA/INGRESOS")
    //Ganancia Pelicula
    val revenue: List[Double] = dataMap
      .flatMap(row =>
        row.get("revenue") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toDouble).toOption)) // List[Option(Long)]

    //Muestra del Promedio
    print("PROMEDIO:")
    println(avgB(revenue))

    //Muestra de la Moda
    print("MODA:")
    println(calcularModa(revenue))

    //Muestra de la Desviacion Estandar
    print("DESVIACION ESTANDAR:")
    println(desviacionEstandar(revenue))

    //Muestra de lo Maximo
    print("MAXIMO:")
    println(maxA(revenue))

    //Muestra de lo Minimo
    print("MINIMO:")
    println(minA(revenue))

    //////////////////////////////////////////////////////////////////////////
    println("4                         DURACION PELICULA")
    //Duracion Pelicula
    val runtime: List[Double] = dataMap
      .flatMap(row =>
        row.get("runtime") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toDouble).toOption)) // List[Option(Long)]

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
    
    //////////////////////////////////////////////////////////////////////////
    println("5                         PROMEDIO VOTOS PELICULA")
    //Promedio Votos Pelicula
    val vote_average: List[Double] = dataMap
      .flatMap(row =>
        row.get("vote_average") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toDouble).toOption)) // List[Option(Long)]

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

    //////////////////////////////////////////////////////////////////////////
    println("6                         RECUENTO VOTOS PELICULA")
    //Recuento Votos Pelicula
    val vote_count: List[Double] = dataMap
      .flatMap(row =>
        row.get("vote_average") // List[Option(String)]
          .flatMap(idgt => // List[String]
            scala.util.Try(idgt.toDouble).toOption)) // List[Option(Long)]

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


  //////////////////////////////////////////////////////////////////////////
  //Promedio
  def avgB(lista: List[Double]): Double = {
    val sumCount: (Double, Int) = lista.filter(_ > 0).foldLeft((0.0, 0)) { (t2, currVal) =>
      (t2._1 + currVal.toDouble, t2._2 + 1)
    }
    sumCount._1 / sumCount._2
  }

  //Moda
  def calcularModa(datos: List[Double]): List[Int] = {

    val frecuencias = datos.filter(_ > 0).groupBy(identity).map { case (k, v) => (k, v.size) }
    val maxFrecuencia = frecuencias.values.max
    frecuencias.filter(_._2 == maxFrecuencia).keys.map(_.toInt).toList
  }

  //Desviacion Estandar
  def desviacionEstandar(datos: List[Double]): Double = {
    val sumCount = datos.filter(_ > 0).foldLeft((0.0, 0)) { (t2, currVal) =>
      (t2._1 + currVal.toDouble, t2._2 + 1)
    }
    val media = sumCount._1 / sumCount._2
    val d = datos.map(_.toDouble).map(x => math.pow(x - media, 2)).sum / (sumCount._2 - 1)
    math.sqrt(d)
  }

  //Maximo
  def maxA(datos: List[Double]): Int = {
    datos.max.toInt
  }

  //Minimo
  def minA(datos: List[Double]): Int = {
    datos.min.toInt
  }

}


```


**STRING/BOOLEAN: Conteo de Frecuencias**


Codigo:

```scala


package ec.edu.utpl.prencencial.computacion.pfr.integrador
import com.github.tototoshi.csv.DefaultCSVFormat
import com.github.tototoshi.csv.*
import java.io.File

object Proyecto_STRING_BOOLEAN {

  @main
  def genereted_2(): Unit = {
    implicit object CSVFormat extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\pi_movies_complete.csv"
    val reader: CSVReader = CSVReader.open(new File(filePath))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()
    
    //////////////////////////////////////////////////////////////////////////
    println("1                         Adult_1")
    //Indica si es para Adultow
    val listAdult: List[String] = dataMap
      .flatMap(row => row.get("adult"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(listAdult))
    
    //////////////////////////////////////////////////////////////////////////
    println("3                        imdb_id Pelicula _1.2")
    //imdb_id Pelicula
    val list_imdb_id: List[String] = dataMap
      .flatMap(row => row.get("imdb_id"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_imdb_id))

    //////////////////////////////////////////////////////////////////////////
    println("4                         Lenguaje Original_1.3")
    //Lenguaje Original
    val list_original_language: List[String] = dataMap
      .flatMap(row => row.get("original_language"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_original_language))

    //////////////////////////////////////////////////////////////////////////
    println("8                         Pagina Web_1.4")
    //URL Pagina Web
    val listhomepage: List[String] = dataMap
      .flatMap(row => row.get("homepage"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(listhomepage))

    //////////////////////////////////////////////////////////////////////////
    println("11                         Video Pelicula_1.5")
    //Video Pelicula
    val list_video: List[String] = dataMap
      .flatMap(row => row.get("video"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_video))

    //////////////////////////////////////////////////////////////////////////
    println("12                        Fecha_6")
    //Fecha
    val list_release_date: List[String] = dataMap
      .flatMap(row => row.get("release_date"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_release_date))

    //////////////////////////////////////////////////////////////////////////

    println("2                       id Pelicula")
    //id Pelicula
    val list_id: List[String] = dataMap
      .flatMap(row => row.get("id"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_id))


    //////////////////////////////////////////////////////////////////////////


    println("5                         Titulo Original")
    //Titulo Original
    val list_original_title: List[String] = dataMap
      .flatMap(row => row.get("original_title"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_original_title))


    //////////////////////////////////////////////////////////////////////////


    println("6                         Resumen Pelicula")
    //Resumen Pelicula
    val list_overview: List[String] = dataMap
      .flatMap(row => row.get("overview"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_overview))

    //////////////////////////////////////////////////////////////////////////

    println("7                        poster_path Pelicula")
    //poster_path Pelicula
    val list_poster_path: List[String] = dataMap
      .flatMap(row => row.get("poster_path"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_poster_path))

    //////////////////////////////////////////////////////////////////////////

    println("9                         Slogan de la película  ")
    //Slogan de la película
    val list_tagline: List[String] = dataMap
      .flatMap(row => row.get("tagline"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_tagline))

    //////////////////////////////////////////////////////////////////////////

    println("10                         Título de la película  ")
    //Título de la película
    val list_title: List[String] = dataMap
      .flatMap(row => row.get("title"))

    print("CONTEO DE FRECUENCIAS:")
    println(contarFrecuencias(list_title))

  }
  
  //////////////////////////////////////////////////////////////////////////
  //Conteo de Frecuencias
  def contarFrecuencias(datos: List[String]): Map[String, Int] = {
    datos
      .groupBy(identity)
      .map(entry => (entry._1, entry._2.length))
  }

}


```



