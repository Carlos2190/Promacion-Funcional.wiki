**keywords**

```scala

// Importamos las librerías necesarias
import play.api.libs.json.{JsArray, JsObject, Json}
import com.github.tototoshi.csv._
import java.io.{File, PrintWriter}
import scala.util.{Failure, Success, Try}


object keywords_complete {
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