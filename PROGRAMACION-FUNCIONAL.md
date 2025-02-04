**keywords**

```scala

// Importamos las librerías necesarias
import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

object keywords_complete {

  // Función para procesar las palabras clave en la columna proporcionada
  def keywords(col: List[String]): (List[(Int, String)], Int, Int) = {
    var validCount = 0 // Contador para entradas válidas
    var invalidCount = 0 // Contador para entradas inválidas
    var correctedCount = 0 // Contador para entradas corregidas

    // Usamos una lista mutable para almacenar los resultados válidos
    val validResults = scala.collection.mutable.ListBuffer.empty[(Int, String)]

    // Procesamos cada valor en la columna
    col.map(_.replaceAll("'", "\"")).foreach { value =>
      if (value.trim.isEmpty) { // Verificamos si la entrada está vacía
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        // Función interna para transformar el valor si hay un error
        def transformValue(value: String): String = {
          value
            .replace(", \"", ", =") // Reemplaza partes específicas del string
            .replace("{\"", "{=")
            .replace("\": \"", "=: =")
            .replace("\": ", "=: ")
            .replace("\", ", "=, ")
            .replace("\"}", "=}")
            .replace("\"", "")
            .replace("=", "\"")
            .replace("\\", "-")
            .replace("211703, \"name\": \"death", "211703, \"name\": \"death\"}]")
        }

        // Intentamos analizar el JSON
        Try(Json.parse(value)) match {
          case Success(jsvalue) => // Si el análisis es exitoso
            validCount += 1 // Contamos como válido
            // Extraemos las entradas necesarias del JSON
            val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
              (jsObjt \ "id").as[Int],
              (jsObjt \ "name").as[String]
            ))
            validResults ++= entries // Agregamos las entradas válidas a validResults

          case Failure(exception) => // Si falla el análisis
            val originalValue = value
            var isCorrected = false // Indicador para saber si se corrigió el error

            // Transformamos el valor con la función definida
            val correctedValue = transformValue(value)

            // Intentamos analizar el JSON corregido
            Try(Json.parse(correctedValue)) match {
              case Success(jsvalue) =>
                // Extraemos las entradas necesarias nuevamente
                val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
                  (jsObjt \ "id").as[Int],
                  (jsObjt \ "name").as[String]
                ))
                validResults ++= entries // Agregamos las entradas válidas
                correctedCount += 1 // Contamos como corregida
                isCorrected = true // Marcamos que se corrigió el error

              case Failure(_) =>
                // Si también falla el análisis después de la corrección, informamos del error
                println(s"Error: ${exception.getMessage} con valor: $originalValue")
            }

            // Si no se corrigió, se cuenta como inválido
            if (!isCorrected) {
              invalidCount += 1
            }
        }
      }
    }

    // Retorna las entradas válidas, la cuenta de válidas y la de inválidas
    (validResults.toList, validCount + correctedCount, invalidCount)
  }

  @main def processjson1(): Unit = {
    // Definición de la ruta del archivo CSV y el archivo SQL de salida
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_keywords.sql"

    // Configuración del formato CSV, especificando el delimitador
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abrimos el archivo CSV y leemos su contenido en un mapa de listas
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    // Extraemos los datos de la columna "keywords" del mapa de datos
    val columnData: List[String] = dataMap.flatMap(_.get("keywords"))

    // Llama a la función para procesar  keywords
    val (validResults, totalValidCount, invalidCount) = keywords(columnData)

    // Imprimir solo las entradas válidas (incluidas las corregidas)
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    // Imprimir totales de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Genera el archivo SQL para insertar las palabras clave válidas
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (id, name) =>
        // Crea la declaración SQL para cada entrada válida
        val sqlStatement = s"INSERT INTO keywords (id, name) VALUES ($id, '$name');"
        writer.println(sqlStatement) // Escribe la declaración en el archivo
      }
    } finally {
      writer.close() // Cierra el `PrintWriter` para liberar recursos
    }

    // Imprime la ubicación donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }
}

```
**Ratings**

```scala

import play.api.libs.json.{JsArray, JsObject, Json, JsSuccess}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import java.time.Instant
import java.time.ZoneId
import java.time.format.DateTimeFormatter
import scala.util.{Try, Success, Failure}

object Ratings_complete {

  // Función para procesar las entradas de producción de países
  def ratings(col: List[String]): (List[(Int, Double, String)], Int, Int) = {
    var validCount = 0 // Contador de entradas válidas
    var invalidCount = 0 // Contador de entradas inválidas
    val validResults = scala.collection.mutable.ListBuffer.empty[(Int, Double, String)]

    // Procesa cada valor en la columna
    col.foreach { value =>
      if (value.trim.isEmpty) { // Verifica si la entrada está vacía
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        // Intenta analizar el JSON
        Try(Json.parse(value)) match {
          case Success(jsvalue) => // Si el JSON se analiza correctamente
            jsvalue match {
              case jsArray: JsArray => // Si es un array JSON
                // Procesa cada elemento del array JSON
                jsArray.value.foreach { elem =>
                  processJsonElement(elem, validResults, () => {
                    invalidCount += 1 // Aumenta el contador de inválidos si falla el análisis
                  })
                }

              case jsObj: JsObject => // Si es un objeto JSON
                // Procesa el objeto JSON
                processJsonElement(jsObj, validResults, () => {
                  invalidCount += 1
                })

              case _ => // Si no es ni un array ni un objeto
                println(s"Error: Se esperaba un JsArray o JsObject, pero encontrado: $jsvalue")
                invalidCount += 1 // Aumenta el contador de inválidos
            }

          case Failure(exception) => // Si hay un error al analizar
            println(s"Error parsing JSON: ${exception.getMessage} for value: $value")
            invalidCount += 1 // Aumenta el contador de inválidos
        }
      }
    }

    // Retorna las entradas válidas, la cuenta de válidas y la de inválidas
    (validResults.toList, validResults.size, invalidCount)
  }

  // Procesa un elemento JSON para extraer datos
  def processJsonElement(jsValue: play.api.libs.json.JsValue, validResults: scala.collection.mutable.ListBuffer[(Int, Double, String)], onError: () => Unit): Unit = {
    // Intenta validar los campos necesarios del JSON
    val userIdOpt = (jsValue \ "userId").validate[Int]
    val ratingOpt = (jsValue \ "rating").validate[Double]
    val timestampOpt = (jsValue \ "timestamp").validate[Long]

    // Comprobamos los valores de los campos
    (userIdOpt, ratingOpt, timestampOpt) match {
      case (JsSuccess(userId, _), JsSuccess(rating, _), JsSuccess(timestamp, _)) =>
        // Si todos los campos son válidos, convertimos el timestamp
        val dateTime = Instant.ofEpochSecond(timestamp) // Convierte el timestamp a un objeto Instant
        val formattedDate = DateTimeFormatter.ofPattern("yyyy-MM-dd").withZone(ZoneId.of("UTC")).format(dateTime)
        validResults += ((userId, rating, formattedDate)) // Agrega los resultados válidos a la lista
      case _ => // Si alguno de los campos no es válido
        println(s"Error: Uno o más campos en el objeto JSON no son válidos: $jsValue")
        onError() // En caso de que falte alguno de los campos, ejecuta la función de error
    }
  }


  @main def processjson3(): Unit = {
    // Ruta del archivo CSV a leer
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    // Ruta donde se generará el archivo SQL
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_ratings.sql"

    // Configuración de formato para el CSV
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';' // Especifica que el delimitador es un punto y coma
    }

    // Abre el archivo CSV y lee su contenido en un mapa de listas
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()


    // Obtiene los datos JSON de la columna "ratings"
    val columnData: List[String] = dataMap.flatMap(_.get("ratings")) // Cambia a la columna apropiada

    // Llama a la función para procesar los datos y obtiene los resultados válidos, cuenta válidas e inválidas
    val (validResults, totalValidCount, invalidCount) = ratings(columnData)

    // Imprimir solo las entradas válidas
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    // Imprimir total de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Generar el archivo SQL para los resultados válidos
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (userId, rating, timestamp) =>
        // Genera la instrucción SQL asegurando el timestamp está correctamente formateado
        val sqlStatement = s"INSERT INTO ratings (userId, rating, timestamp) VALUES ($userId, $rating, '$timestamp');"
        writer.println(sqlStatement) // Escribe la declaración SQL al archivo
      }
    } finally {
      writer.close() // Cierra el `PrintWriter` para liberar recursos
    }

    // Imprime la ruta donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }
}

```
**cast**

```scala

import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

object cast_complete {

  // Función para procesar los datos de la columna "crew"
  def processCrewData(col: List[String]): (List[(Int, String, String, Int, Int, String, Int, String)], Int, Int) = {
    var validCount = 0 // Contador para entradas válidas
    var invalidCount = 0 // Contador para entradas inválidas
    var correctedCount = 0 // Contador para entradas corregidas

    // Usamos una lista mutable para almacenar los resultados válidos
    val validResults = scala.collection.mutable.ListBuffer.empty[(Int, String, String, Int, Int, String, Int, String)]

    // Procesamos cada valor en la columna
    col.map(_.replaceAll("'", "\"")).foreach { value =>
      if (value.trim.isEmpty) { // Verificamos si la entrada está vacía
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        // Función interna para transformar el valor si hay un error
        def transformValue(value: String): String = {
          var modifiedCrew = value
            .replace("None", "\"None\"")
            .replace("/", "")
            .replace("\\", "")
            .replace(", \"", ", =")
            .replace("{\"", "{=")
            .replace("\": \"", "=: =")
            .replace("\": ", "=: ")
            .replace("\", ", "=, ")
            .replace("\"}", "=}")
            .replace("\"", "")
            .replace("=", "\"")
            .replace("Author, \"Last Battle", "Author, Last Battle")
            .replace("\"Chibi, \"The", "\"Chibi, The")


          modifiedCrew // Aquí simplemente devolvemos la cadena modificada
        }

        // Intentamos analizar el JSON
        Try(Json.parse(value)) match {
          case Success(jsvalue) => // Si el análisis es exitoso
            validCount += 1 // Contamos como válido
            // Extraemos las entradas necesarias del JSON
            val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
              (jsObjt \ "cast_id").as[Int],
              (jsObjt \ "character").as[String],
              (jsObjt \ "credit_id").as[String],
              (jsObjt \ "gender").as[Int],
              (jsObjt \ "id").as[Int],
              (jsObjt \ "name").as[String],
              (jsObjt \ "order").as[Int],
              (jsObjt \ "profile_path").as[String]
            ))
            validResults ++= entries // Agregamos las entradas válidas a validResults

          case Failure(exception) => // Si falla el análisis
            val originalValue = value
            var isCorrected = false // Indicador para saber si se corrigió el error

            // Transformamos el valor con la función definida
            val correctedValue = transformValue(value)

            // Intentamos analizar el JSON corregido
            Try(Json.parse(correctedValue)) match {
              case Success(jsvalue) =>
                // Extraemos las entradas necesarias nuevamente
                val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
                  (jsObjt \ "cast_id").as[Int],
                  (jsObjt \ "character").as[String],
                  (jsObjt \ "credit_id").as[String],
                  (jsObjt \ "gender").as[Int],
                  (jsObjt \ "id").as[Int],
                  (jsObjt \ "name").as[String],
                  (jsObjt \ "order").as[Int],
                  (jsObjt \ "profile_path").as[String]
                ))
                validResults ++= entries // Agregamos las entradas válidas
                correctedCount += 1 // Contamos como corregida
                isCorrected = true // Marcamos que se corrigió el error

              case Failure(_) =>
                // Si también falla el análisis después de la corrección, informamos del error
                println(s"Error: ${exception.getMessage} con valor: $originalValue")
            }

            // Si no se corrigió, se cuenta como inválido
            if (!isCorrected) {
              invalidCount += 1
            }
        }
      }
    }

    // Retorna las entradas válidas, la cuenta de válidas y la de inválidas
    (validResults.toList, validCount + correctedCount, invalidCount)
  }


  @main def processjson7(): Unit = {
    // Definición de la ruta del archivo CSV y el archivo SQL de salida
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_cast.sql"

    // Configuración del formato CSV, especificando el delimitador
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abrimos el archivo CSV y leemos su contenido en un mapa de listas
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    // Extraemos los datos de la columna "cast" del mapa de datos
    val columnData: List[String] = dataMap.flatMap(_.get("cast"))

    // Llama a la función para procesar los datos de la columna "cast"
    val (validResults, totalValidCount, invalidCount) = processCrewData(columnData)

    // Imprimir solo las entradas válidas (incluidas las corregidas)
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    // Imprimir totales de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Genera el archivo SQL para insertar los datos válidos
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (cast_id, character, credit_id, gender, id, name,order, profile_path) =>
        // Crea la declaración SQL para cada entrada válida
        val sqlStatement = s"INSERT INTO cast (cast_id, character, credit_id, gender, id, name, order,profile_path) VALUES ('$cast_id', '$character', $credit_id, $gender, '$id', '$name', '$order', '$profile_path');"
        writer.println(sqlStatement) // Escribe la declaración en el archivo
      }
    } finally {
      writer.close() // Cierra el `PrintWriter` para liberar recursos
    }

    // Imprime la ubicación donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }
}

```
**crew**

```scala
import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

object crew_complete {

  // Función para procesar los datos de la columna "crew"
  def processCrewData(col: List[String]): (List[(String, String, Int, Int, String, String, String)], Int, Int) = {
    var validCount = 0 // Contador para entradas válidas
    var invalidCount = 0 // Contador para entradas inválidas
    var correctedCount = 0 // Contador para entradas corregidas

    // Usamos una lista mutable para almacenar los resultados válidos
    val validResults = scala.collection.mutable.ListBuffer.empty[(String, String, Int, Int, String, String, String)]

    // Procesamos cada valor en la columna
    col.map(_.replaceAll("'", "\"")).foreach { value =>
      if (value.trim.isEmpty) { // Verificamos si la entrada está vacía
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        // Función interna para transformar el valor si hay un error
        def transformValue(value: String): String = {
          var modifiedCrew = value
            .replace("None", "\"None\"")
            .replace(", \"", ", =")
            .replace("{\"", "{=")
            .replace("\": \"", "=: =")
            .replace("\": ", "=: ")
            .replace("\", ", "=, ")
            .replace("\"}", "=}")
            .replace("\"", "")
            .replace("=", "\"")
            .replace("}, {\"credit_id\": \"56817c77c3a3684be9010a6b\", \"departme", "}]")

          modifiedCrew // Aquí simplemente devolvemos la cadena modificada
        }

        // Intentamos analizar el JSON
        Try(Json.parse(value)) match {
          case Success(jsvalue) => // Si el análisis es exitoso
            validCount += 1 // Contamos como válido
            // Extraemos las entradas necesarias del JSON
            val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
              (jsObjt \ "credit_id").as[String],
              (jsObjt \ "department").as[String],
              (jsObjt \ "gender").as[Int],
              (jsObjt \ "id").as[Int],
              (jsObjt \ "job").as[String],
              (jsObjt \ "name").as[String],
              (jsObjt \ "profile_path").as[String]
            ))
            validResults ++= entries // Agregamos las entradas válidas a validResults

          case Failure(exception) => // Si falla el análisis
            val originalValue = value
            var isCorrected = false // Indicador para saber si se corrigió el error

            // Transformamos el valor con la función definida
            val correctedValue = transformValue(value)

            // Intentamos analizar el JSON corregido
            Try(Json.parse(correctedValue)) match {
              case Success(jsvalue) =>
                // Extraemos las entradas necesarias nuevamente
                val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
                  (jsObjt \ "credit_id").as[String],
                  (jsObjt \ "department").as[String],
                  (jsObjt \ "gender").as[Int],
                  (jsObjt \ "id").as[Int],
                  (jsObjt \ "job").as[String],
                  (jsObjt \ "name").as[String],
                  (jsObjt \ "profile_path").as[String]
                ))
                validResults ++= entries // Agregamos las entradas válidas
                correctedCount += 1 // Contamos como corregida
                isCorrected = true // Marcamos que se corrigió el error

              case Failure(_) =>
                // Si también falla el análisis después de la corrección, informamos del error
                println(s"Error: ${exception.getMessage} con valor: $originalValue")
            }

            // Si no se corrigió, se cuenta como inválido
            if (!isCorrected) {
              invalidCount += 1
            }
        }
      }
    }

    // Retorna las entradas válidas, la cuenta de válidas y la de inválidas
    (validResults.toList, validCount + correctedCount, invalidCount)
  }

  @main def processjson5(): Unit = {
    // Definición de la ruta del archivo CSV y el archivo SQL de salida
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_crew.sql"

    // Configuración del formato CSV, especificando el delimitador
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abrimos el archivo CSV y leemos su contenido en un mapa de listas
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    // Extraemos los datos de la columna "crew" del mapa de datos
    val columnData: List[String] = dataMap.flatMap(_.get("crew"))

    // Llama a la función para procesar los datos de la columna "crew"
    val (validResults, totalValidCount, invalidCount) = processCrewData(columnData)

    // Imprimir solo las entradas válidas (incluidas las corregidas)
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    // Imprimir totales de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Genera el archivo SQL para insertar los datos válidos
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (creditId, department, gender, id, job, name, profilePath) =>
        // Crea la declaración SQL para cada entrada válida
        val sqlStatement = s"INSERT INTO crew (credit_id, department, gender, id, job, name, profile_path) VALUES ('$creditId', '$department', $gender, $id, '$job', '$name', '${profilePath}');"
        writer.println(sqlStatement) // Escribe la declaración en el archivo
      }
    } finally {
      writer.close() // Cierra el `PrintWriter` para liberar recursos
    }

    // Imprime la ubicación donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }
}

```
**genres**

```scala

// Importar las librerías necesarias para procesar JSON y CSV
import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

// Definir el objeto principal de la aplicación
object generes_complete {

  // Función para limpiar los géneros y hacerlos válidos en JSON
  def cleanGenres(genres: String): String = {
    var cleaned = genres.replaceAll("'", "\"") // Reemplazar comillas simples por dobles

    // Intentar parsear el JSON para verificar si es válido
    if (!Try(Json.parse(cleaned)).isSuccess) {
      // Si el JSON no es válido, realizar varias limpiezas
      if (cleaned.endsWith("},")) {
        cleaned = cleaned.dropRight(2) // Eliminar el último '},'
      } else if (cleaned.endsWith("}")) {
        cleaned = cleaned.dropRight(1) // Eliminar el último '}'
      } else if (cleaned.endsWith(", {") || cleaned.endsWith(",{")) {
        cleaned = cleaned.dropRight(4) // Eliminar ', {'
      }

      // Asegurarse de que la cadena termine correctamente
      if (!cleaned.endsWith("\"") && !cleaned.endsWith("}") && !cleaned.endsWith("]")) {
        cleaned += "\"" // Agregar una comilla doble si es necesario
      }

      // Asegurar que se cierre correctamente el JSON
      if (!cleaned.endsWith("}]")) {
        cleaned += "}]"
      }
    }

    cleaned // Retornar la cadena limpiada
  }

  // Función para procesar la lista de géneros
  def processGenres(col: List[String]): (List[(Int, String)], Int, Int) = {
    var validCount = 0 // Contador de entradas válidas
    var invalidCount = 0 // Contador de entradas inválidas
    var correctedCount = 0 // Contador de entradas corregidas

    // Lista mutable para almacenar resultados válidos
    val validResults = scala.collection.mutable.ListBuffer.empty[(Int, String)]

    // Iterar sobre cada valor de la lista de géneros
    col.foreach { value =>
      if (value.trim.isEmpty) {
        invalidCount += 1 // Incrementar contador de inválidos si la entrada está vacía
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        // Intentar parsear el valor como JSON
        Try(Json.parse(value.replaceAll("'", "\""))) match {
          case Success(jsValue) =>
            validCount += 1 // Incrementar contador de válidos
            // Extraer entradas de JSON válidas
            val entries = jsValue.as[JsArray].value.flatMap(_.asOpt[JsObject]).flatMap { jsObj =>
              for {
                id <- (jsObj \ "id").asOpt[Int] // Extraer ID
                name <- (jsObj \ "name").asOpt[String] // Extraer nombre
              } yield (id, name) // Retornar como tupla
            }
            validResults ++= entries // Agregar entradas válidas a la lista

          case Failure(_) =>
            invalidCount += 1 // Incrementar contador de inválidos en caso de error
            println(s"Error al analizar JSON: $value")

            // Intentar limpiar el valor incorrecto
            val cleanedValue = cleanGenres(value)

            // Intentar parsear nuevamente el valor corregido
            Try(Json.parse(cleanedValue)) match {
              case Success(jsValue) =>
                validCount += 1 // Incrementar contador de válidos
                val entries = jsValue.as[JsArray].value.flatMap(_.asOpt[JsObject]).flatMap { jsObj =>
                  for {
                    id <- (jsObj \ "id").asOpt[Int] // Extraer ID
                    name <- (jsObj \ "name").asOpt[String] // Extraer nombre
                  } yield (id, name) // Retornar como tupla
                }
                validResults ++= entries // Agregar entradas válidas a la lista
                correctedCount += 1 // Incrementar contador de entradas corregidas

              case Failure(_) =>
                // Si el JSON corregido aún no es válido, registrar el error
                println(s"Error al analizar JSON corregido: $cleanedValue")
            }
        }
      }
    }

    // Retornar la lista de resultados válidos y los contadores de válidos e inválidos
    (validResults.toList, validCount + correctedCount, invalidCount)
  }


  @main def processGenres(): Unit = {
    // Definir la ruta al archivo CSV de entrada y al archivo SQL de salida
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_genres.sql"

    // Configurar el delimitador del CSV (en este caso, `;`)
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abrir el archivo CSV y leer su contenido en un mapa, usando los encabezados como claves
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()


    // Obtener los datos de la columna "genres" del CSV
    val columnData: List[String] = dataMap.flatMap(_.get("genres"))

    // Procesar los géneros y obtener los resultados
    val (validResults, totalValidCount, invalidCount) = processGenres(columnData)

    // Imprimir las entradas válidas encontradas, incluyendo las corregidas
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println) // Imprimir cada entrada válida

    // Imprimir el conteo total de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Inicializar el escritor para crear el archivo SQL
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (id, name) =>
        // Crear la declaración SQL para cada entrada válida
        val sqlStatement = s"INSERT INTO genres (id, name) VALUES ($id, '$name');"
        writer.println(sqlStatement) // Escribir la declaración en el archivo
      }
    } finally {
      writer.close() // Cerrar el PrintWriter para liberar recursos
    }

    // Imprimir la ubicación donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }


}

```
**production_companies**

```scala

// Importamos las librerías necesarias
import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

object production_companies {

  // Función para procesar las palabras clave en la columna proporcionada
  def production_companies(col: List[String]): (List[(Int, String)], Int, Int) = {
    var validCount = 0 // Contador para entradas válidas
    var invalidCount = 0 // Contador para entradas inválidas
    var correctedCount = 0 // Contador para entradas corregidas

    // Usamos una lista mutable para almacenar los resultados válidos
    val validResults = scala.collection.mutable.ListBuffer.empty[(Int, String)]

    // Procesamos cada valor en la columna
    col.map(_.replaceAll("'", "\"")).foreach { value =>
      if (value.trim.isEmpty) { // Verificamos si la entrada está vacía
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        // Función interna para transformar el valor si hay un error
        def transformValue(value: String): String = {
          value
            .replace(", \"", ", =") // Reemplaza partes específicas del string
            .replace("{\"", "{=")
            .replace("\": \"", "=: =")
            .replace("\": ", "=: ")
            .replace("\", ", "=, ")
            .replace("\"}", "=}")
            .replace("\"", "")
            .replace("=", "\"")
            .replace("\\", "-")
            .replace("\"Cinematograph A/S\", \"id\": 536", "\"Cinematograph AS\", \"id\": 536}]")

        }

        // Intentamos analizar el JSON
        Try(Json.parse(value)) match {
          case Success(jsvalue) => // Si el análisis es exitoso
            validCount += 1 // Contamos como válido
            // Extraemos las entradas necesarias del JSON
            val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
              (jsObjt \ "id").as[Int],
              (jsObjt \ "name").as[String]
            ))
            validResults ++= entries // Agregamos las entradas válidas a validResults

          case Failure(exception) => // Si falla el análisis
            val originalValue = value
            var isCorrected = false // Indicador para saber si se corrigió el error

            // Transformamos el valor con la función definida
            val correctedValue = transformValue(value)

            // Intentamos analizar el JSON corregido
            Try(Json.parse(correctedValue)) match {
              case Success(jsvalue) =>
                // Extraemos las entradas necesarias nuevamente
                val entries = jsvalue.as[JsArray].value.map(_.as[JsObject]).map(jsObjt => (
                  (jsObjt \ "id").as[Int],
                  (jsObjt \ "name").as[String]
                ))
                validResults ++= entries // Agregamos las entradas válidas
                correctedCount += 1 // Contamos como corregida
                isCorrected = true // Marcamos que se corrigió el error

              case Failure(_) =>
                // Si también falla el análisis después de la corrección, informamos del error
                println(s"Error: ${exception.getMessage} con valor: $originalValue")
            }

            // Si no se corrigió, se cuenta como inválido
            if (!isCorrected) {
              invalidCount += 1
            }
        }
      }
    }

    // Retorna las entradas válidas, la cuenta de válidas y la de inválidas
    (validResults.toList, validCount + correctedCount, invalidCount)
  }

  @main def processjson4(): Unit = {
    // Definición de la ruta del archivo CSV y el archivo SQL de salida
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_production_companies.sql"

    // Configuración del formato CSV, especificando el delimitador
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abrimos el archivo CSV y leemos su contenido en un mapa de listas
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()


    // Extraemos los datos de la columna "production_companies" del mapa de datos
    val columnData: List[String] = dataMap.flatMap(_.get("production_companies"))

    // Llama a la función para procesar  production_companies
    val (validResults, totalValidCount, invalidCount) = production_companies(columnData)

    // Imprimir solo las entradas válidas (incluidas las corregidas)
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    // Imprimir totales de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Genera el archivo SQL para insertar las palabras clave válidas
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (id, name) =>
        // Crea la declaración SQL para cada entrada válida
        val sqlStatement = s"INSERT INTO production_companies (id, name) VALUES ($id, '$name');"
        writer.println(sqlStatement) // Escribe la declaración en el archivo
      }
    } finally {
      writer.close() // Cierra el `PrintWriter` para liberar recursos
    }

    // Imprime la ubicación donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }
}

```
**production_countries**

```scala

import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Try, Success, Failure}

object production_countries_complete {

  def production_countries(col: List[String]): (List[(String, String)], Int, Int) = {
    var validCount = 0
    var invalidCount = 0
    var validResults = scala.collection.mutable.ListBuffer.empty[(String, String)]

    col.map(_.replaceAll("'", "\"")).foreach { value =>
      if (value.trim.isEmpty) {
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        Try(Json.parse(value)) match {
          case Success(jsvalue) =>
            jsvalue match {
              case jsArray: JsArray =>
                validCount += 1
                val entries = jsArray.value.toList.map(_.as[JsObject]).map(jsObjt => (
                  (jsObjt \ "iso_3166_1").as[String],
                  (jsObjt \ "name").as[String]
                ))
                validResults ++= entries

              case jsObj: JsObject =>
                validCount += 1
                // Si es un JsObject, lo convertimos a una lista de tamaño 1
                val iso = (jsObj \ "iso_3166_1").as[String]
                val name = (jsObj \ "name").as[String]
                validResults += ((iso, name))

              case _ =>
                println(s"Error: Se esperaba un JsArray o JsObject, pero encontrado: $jsvalue")
                invalidCount += 1
            }

          case Failure(exception) =>
            println(s"Error parsing JSON: ${exception.getMessage} for value: $value")
            invalidCount += 1
        }
      }
    }

    (validResults.toList, validCount, invalidCount)
  }

  @main def processjson2  (): Unit = {
    // Definiendo el path del CSV y abriéndolo
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_production_countries.sql"

    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    val columnData: List[String] = dataMap.flatMap(_.get("production_countries")) // Cambia a la columna apropiada
    val (validResults, totalValidCount, invalidCount) = production_countries(columnData)

    // Imprimir solo las entradas válidas
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    // Imprimir total de entradas válidas e inválidas
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Generar el archivo SQL
    val writer = new PrintWriter(new File(filePath))
    validResults.foreach { case (iso_3166_1, name) =>
      val sqlStatement = s"INSERT INTO production_countries (iso_3166_1, name) VALUES ('$iso_3166_1', '$name');"
      writer.println(sqlStatement)
    }
    writer.close()
    println(s"Archivo SQL generado: $filePath")
  }
}

```
**spoken_languages**

```scala

import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

object spoken_languages {
  
  // Función para limpiar y validar datos de idiomas
  def cleanAndValidateLanguages(languageData: String): String = {
    var cleaned = languageData.replaceAll("'", "\"") // Reemplazar ' por "
  
    // Intentar parsear el JSON para verificar su validez
    if (!Try(Json.parse(cleaned)).isSuccess) {
      // Aplicar limpieza si el JSON no es válido
      if (cleaned.endsWith("},")) cleaned = cleaned.dropRight(2) // Eliminar el último '},'
      else if (cleaned.endsWith("}")) cleaned = cleaned.dropRight(1) // Eliminar el último '}'
      else if (cleaned.endsWith(", {") || cleaned.endsWith(",{")) cleaned = cleaned.dropRight(4) // Eliminar ', {'
  
      if (!cleaned.endsWith("\"") && !cleaned.endsWith("}") && !cleaned.endsWith("]")) cleaned += "\""
      if (!cleaned.endsWith("}]")) cleaned += "}]"
  
      // Limpieza adicional de caracteres
      cleaned = cleaned.replace("\\", "").replace("None", "\"None\"")
    }
  
    cleaned
  }
  
  // Función para procesar y extraer datos de idiomas
  def processLanguages(col: List[String]): (List[(String, String)], Int, Int) = {
    var validCount = 0
    var invalidCount = 0
    var correctedCount = 0
  
    val validResults = scala.collection.mutable.ListBuffer.empty[(String, String)]
  
    col.foreach { value =>
      if (value.trim.isEmpty) {
        invalidCount += 1
        println("Entrada vacía encontrada y se cuenta como inválida.")
      } else {
        Try(Json.parse(value.replaceAll("'", "\""))) match {
          case Success(jsvalue) =>
            validCount += 1
            val entries = jsvalue.as[JsArray].value.flatMap(_.asOpt[JsObject]).flatMap { jsObjt =>
              for {
                iso_639_1 <- (jsObjt \ "iso_639_1").asOpt[String]
                name <- (jsObjt \ "name").asOpt[String]
              } yield (iso_639_1, name)
            }
            validResults ++= entries
  
          case Failure(exception) =>
            invalidCount += 1
            println(s"Error al analizar JSON: ${exception.getMessage} con valor: $value")
            val cleanedValue = cleanAndValidateLanguages(value) // Limpiar el valor que falló
  
            // Volver a intentar parsear el JSON del valor corregido
            Try(Json.parse(cleanedValue)) match {
              case Success(jsvalue) =>
                validCount += 1
                val entries = jsvalue.as[JsArray].value.flatMap(_.asOpt[JsObject]).flatMap { jsObjt =>
                  for {
                    iso_639_1 <- (jsObjt \ "iso_639_1").asOpt[String]
                    name <- (jsObjt \ "name").asOpt[String]
                  } yield (iso_639_1, name)
                }
                validResults ++= entries
                correctedCount += 1 // Contar como corregido
  
              case Failure(_) =>
                println(s"Error al analizar JSON corregido con valor: $cleanedValue")
            }
        }
      }
    }
  
    (validResults.toList, validCount + correctedCount, invalidCount)
  }
  
  // Función para escribir resultados en un archivo SQL
  def writeToSqlFile(filePath: String, validResults: List[(String, String)]): Unit = {
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (iso_639_1, name) =>
        val sqlStatement = s"INSERT INTO spoken_languages (iso_639_1, name) VALUES ('$iso_639_1', '$name');"
        writer.println(sqlStatement) // Escribe la declaración en el archivo
      }
    } finally {
      writer.close() // Cierra el `PrintWriter` para liberar recursos
    }
  }
  
  // Objeto principal para proceso de lenguajes hablados

  @main def processjson8(): Unit = {
    val pathToCsv = "C:\\Users\\Usuario iTC\\Documents\\FUNDAMENTOS DE BASE DE DATOS\\pi_movies_complete_bpic.csv"
    val filePath = "C:\\Users\\Usuario iTC\\Documents\\PROGRAMACION FUNCIONAL Y REACTIVA\\insert_spoken_languages.sql"

    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abrimos el archivo CSV y leemos su contenido en un mapa de listas
    val reader = CSVReader.open(new File(pathToCsv))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    // Extraemos los datos de la columna "spoken_languages" del mapa de datos
    val columnData: List[String] = dataMap.flatMap(_.get("spoken_languages"))

    // Llama a la función para procesar los datos de la columna "spoken_languages"
    val (validResults, totalValidCount, invalidCount) = processLanguages(columnData)

    // Imprimir resultados
    println("Entradas válidas (incluyendo las corregidas):")
    validResults.foreach(println)

    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Genera el archivo SQL para insertar los datos válidos
    writeToSqlFile(filePath, validResults)

    // Imprime la ubicación donde se generó el archivo SQL
    println(s"Archivo SQL generado: $filePath")
  }
}
```

**Belongs_to_collection**

```scala
import play.api.libs.json.{JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}

/**
 * Objeto que extrae y limpia la información de la columna "belongs_to_collection" de un archivo CSV,
 * y genera un archivo SQL con los datos válidos.
 */
object BelongsToCollectionExtractor {
  @main def processjson2(): Unit = {
    val Movies: String = "C:\\Users\\marti\\OneDrive\\Documentos\\Programacion Funcional y Reactiva\\pi_movies_complete.csv"
    val filePath = "C:\\Users\\marti\\OneDrive\\Documentos\\Programacion Funcional y Reactiva\\belongs_to_collection.sql"

    // Define el formato CSV con delimitador ';'
    implicit object CSVFormatter extends DefaultCSVFormat {
      override val delimiter: Char = ';'
    }

    // Abre el archivo CSV y lee su contenido en una lista de mapas
    val reader = CSVReader.open(new File(Movies))
    val dataMap: List[Map[String, String]] = reader.allWithHeaders()

    /**
     * Función que limpia y normaliza valores JSON defectuosos en la columna "belongs_to_collection".
     *
     * @param value String con el contenido JSON potencialmente defectuoso.
     * @return String con el JSON corregido.
     */
    def cleanJson(value: String): String = {
      value.replace("'", "\"") // Reemplaza comillas simples por dobles
        .replace("None", "null") // Reemplaza "None" por "null"
        .replace(", \"", ", =") // Cambia la estructura del JSON para eliminar errores
        .replace("{\"", "{=")
        .replace("\": \"", "=: =")
        .replace("\": ", "=: ")
        .replace("\", ", "=, ")
        .replace("\"}", "=}")
        .replace("\"", "") // Elimina comillas dobles
        .replace("=", "\"") // Recupera las comillas dobles
    }

    /**
     * Función que extrae y transforma los valores de "belongs_to_collection" en objetos JSON válidos.
     *
     * @param col Lista de strings con los valores de la columna.
     * @return Tupla con la lista de resultados válidos, el número total de valores válidos y el número de inválidos.
     */
    def extractBelongsToCollection(col: List[String]): (List[(Int, String, String, String)], Int, Int) = {
      var validCount = 0
      var invalidCount = 0
      val validResults = scala.collection.mutable.ListBuffer.empty[(Int, String, String, String)]

      col.map(cleanJson).foreach { value =>
        if (value.trim.isEmpty || value == "null" || value.matches("\\d+(\\.\\d+)?")) {
          invalidCount += 1 // Incrementa el contador de inválidos
        } else {
          Try(Json.parse(value)) match {
            case Success(jsvalue: JsObject) =>
              validCount += 1 // Incrementa el contador de válidos
              val jsObj = jsvalue.as[JsObject]
              val id = (jsObj \ "id").asOpt[Int].getOrElse(-1)
              val name = (jsObj \ "name").asOpt[String].getOrElse("")
              val poster_path = (jsObj \ "poster_path").asOpt[String].getOrElse("")
              val backdrop_path = (jsObj \ "backdrop_path").asOpt[String].getOrElse("")
              if (id != -1) validResults += ((id, name, poster_path, backdrop_path))

            case _ =>
              invalidCount += 1
              println(s"Error: Valor inválido - $value") // Muestra el valor inválido en la consola
          }
        }
      }
      (validResults.toList, validCount, invalidCount)
    }

    // Extrae los valores de la columna "belongs_to_collection" del dataset
    val columnData: List[String] = dataMap.flatMap(_.get("belongs_to_collection"))
    val (validResults, totalValidCount, invalidCount) = extractBelongsToCollection(columnData)

    // Imprime los resultados
    println("Entradas válidas extraídas:")
    validResults.foreach(println)
    println(s"\nNúmero de entradas válidas: $totalValidCount")
    println(s"Número de entradas inválidas: $invalidCount")

    // Genera el archivo SQL con los valores válidos
    val writer = new PrintWriter(new File(filePath))
    try {
      validResults.foreach { case (id, name, poster_path, backdrop_path) =>
        val sqlStatement =
          s"INSERT INTO belongs_to_collection (id, name, poster_path, backdrop_path) VALUES ($id, '$name', '$poster_path', '$backdrop_path');"
        writer.println(sqlStatement)
      }
    } finally {
      writer.close()
    }

    println(s"Archivo SQL generado: $filePath")
  }
}

```







