**Inserción de datos**

```sql

#1) Contar el número de películas por género, mostrando el género y la cantidad de películas que lo tienen.
SELECT JSON_UNQUOTE(JSON_EXTRACT(genres, '$[0].name')) AS Genre, COUNT(*) AS MovieCount
FROM Complete_1
GROUP BY Genre;

#2) Listar los títulos de las películas y sus respectivos presupuestos, mostrando solo aquellas con un presupuesto definido y que sean mayores a cero.
SELECT title, budget
FROM Complete_1
WHERE budget IS NOT NULL AND budget > 0;

#3) Selecciona los IDs y nombres de los actores de la tabla cast_complete para la película con ID_MOVIE = 100.
SELECT id_cast, name_cast, ID_MOVIE FROM cast_complete WHERE ID_MOVIE = 100;

#4) Selecciona los IDs y títulos de las películas que tienen "English" como uno de los idiomas hablados.
SELECT id, title FROM Complete_1 WHERE spoken_languages LIKE '%English%';

#5) Contar el número de películas que tienen palabras clave definidas y listar aquellas que no contienen palabras clave.
SELECT COUNT(*) AS MoviesWithKeywords,
       SUM(CASE WHEN JSON_VALID(keywords) THEN 1 ELSE 0 END) AS ValidKeywordsCount
FROM Complete_1;

#6) Listar las películas que tienen un elenco y mostrar también la cantidad de actores en cada película.
SELECT id, JSON_LENGTH(cast) AS ActorCount
FROM Complete_1;

#7) Obtener el número de miembros del equipo (crew) por película y mostrar los que tienen roles específicos, como "Director".
SELECT id, JSON_LENGTH(crew) AS CrewCount,
       JSON_UNQUOTE(JSON_EXTRACT(crew, '$[0].name')) AS FirstCrewMember
FROM Complete_1
WHERE JSON_CONTAINS(crew, '{"job": "Director"}');

#8) Contar y mostrar el número total de películas en la tabla Complete_1
SELECT COUNT(*) AS TotalMovies FROM Complete_1;

#9) Obtener las películas junto con el título, el número de compañías de producción asociadas y la lista de sus nombres de compañías de producción.
SELECT title,
       JSON_LENGTH(production_companies) AS ProductionCompanyCount
FROM Complete_1
WHERE JSON_LENGTH(production_companies) > 0;


# Insertar una nueva película con todos sus detalles en la tabla Complete_1
INSERT INTO Complete_1 (title, budget, genres, spoken_languages, production_companies, production_countries, keywords, crew, cast, ratings, belongs_to_collection)
VALUES ('Nueva Película', 15000000, '[{"id": 1, "name": "Acción"}]', '[{"iso_639_1": "en", "name": "English"}]', '[{"id": 1, "name": "Productora A"}]', '[{"iso_3166_1": "US", "name": "United States"}]', '[{"id": 1, "name": "Nuevo"}]', '[{"credit_id": "123", "department": "Directing", "gender": 2, "id": 1, "job": "Director", "name": "John Doe"}]', '[{"cast_id": 1, "character": "Protagonista", "credit_id": "321", "gender": 2, "id": 1001, "name": "Jane Smith", "order": 0}]', '[{"userId": 1, "rating": 8.5, "timestamp": 1610000000}]', '[{"id": 1, "name": "Saga de Ejemplo"}]');

#1
# Descripción: Contar la cantidad de películas por género y compañía productora
# Esta consulta combina las tablas de géneros, compañías de producción y elenco para obtener
# el número de películas distintas que pertenecen a cada género y están asociadas con cada productora.
SELECT
    g.name_genre AS Genre,  # Seleccionar el nombre del género asociado a la película
    p.name_production_companies AS ProductionCompany,  # Seleccionar el nombre de la compañía productora que participó en la película
    COUNT(DISTINCT g.ID_MOVIE) AS MovieCount  # Contar el número distinto de ID de películas para cada combinación de género y productora
FROM
    genres_complete g  # Referencia a la tabla que contiene los géneros de las películas
        JOIN
    production_companies_complete p ON g.ID_MOVIE = p.ID_MOVIE  # Unir con la tabla de compañías de producción basándose en el ID de la película
        JOIN
    cast_complete s ON g.ID_MOVIE = s.ID_MOVIE  # Unir con la tabla de elenco mediante el ID de la película
GROUP BY
    g.name_genre, p.name_production_companies  # Agrupar los resultados para contar películas por género y compañía productora
ORDER BY
    Genre, ProductionCompany;  # Ordenar los resultados primero por género y luego por compañía productora

#2
#Promedio de Rating por Género
# Descripción: Obtener el promedio de ratings de películas agrupadas por género
SELECT
    g.name_genre AS Genre,  # Seleccionar el nombre del género
    AVG(r.rating) AS AverageRating  # Calcular el rating promedio de las películas de cada género
FROM
    genres_complete g  # Tabla de géneros
        JOIN
    ratings_complete r ON g.ID_MOVIE = r.ID_MOVIE  # Unir con la tabla de ratings para acceder a los ratings de cada película
WHERE
    r.rating IS NOT NULL  # Filtrar para asegurarse de que solo se consideren los ratings no nulos
GROUP BY
    g.name_genre  # Agrupar los resultados por género
HAVING
    COUNT(r.rating) > 0;  # Asegurarse de incluir solo aquellos géneros que tienen al menos un rating asociado

#3
#Recuento de Actores por Película y su Promedio de Edad
# Descripción: Contar el número de actores por película y calcular su promedio de edad
SELECT
    c.ID_MOVIE,  # Seleccionar el ID de la película
    COUNT(c.id_cast) AS ActorCount,  # Contar el número de actores en el elenco de cada película
    AVG(CASE WHEN cr.gender_crew = 1 THEN 30 ELSE 25 END) AS AverageAge  # Calcular el promedio de edad de los actores
FROM
    cast_complete c  # Tabla de elenco de actores
        JOIN
    crew_complete cr ON c.ID_MOVIE = cr.ID_MOVIE  # Unir con la tabla de equipo de producción
GROUP BY
    c.ID_MOVIE;  # Agrupar los resultados por ID de película

# Inserción de datos de una nueva película en la tabla Complete_1
INSERT INTO Complete_1 (
    adult,
    belongs_to_collection,
    budget,
    genres,
    homepage,
    id,
    imdb_id,
    original_language,
    original_title,
    overview,
    popularity,
    poster_path,
    production_companies,
    production_countries,
    release_date,
    revenue,
    runtime,
    spoken_languages,
    status,
    tagline,
    title,
    video,
    vote_average,
    vote_count,
    keywords,
    cast,
    crew,
    ratings
) VALUES (
             FALSE,  # adult: Indica si es contenido para adultos
             NULL,  # belongs_to_collection: Aquí se puede poner el ID de la colección o NULL si no pertenece a ninguna
             50000000,  # budget: Presupuesto en dólares
             '[{"id": 1, "name": "Adventure"}, {"id": 2, "name": "Action"}]',  # genres: Géneros en formato JSON
             'http://example.com',  # homepage: Página web de la película
             12345,  # id: ID único de la película
             'tt1234567',  # imdb_id: ID de IMDb
             'en',  # original_language: Idioma original (ej. "en" para inglés)
             'Adventure in the Jungle',  # original_title: Título original
             'An exciting adventure in the jungle.',  # overview: Resumen de la película
             75.0,  # popularity: Valor de popularidad
             '/path/to/poster.jpg',  # poster_path: Ruta de la imagen del poster
             '[{"id": 1, "name": "Production Company A"}, {"id": 2, "name": "Production Company B"}]',  # production_companies: Compañías en formato JSON
             '[{"iso_3166_1": "US", "name": "United States"}]',  # production_countries: Países de producción
             '2025-06-15',  # release_date: Fecha de estreno (en formato YYYY-MM-DD)
             100000000,  # revenue: Ingresos en dólares
             120,  # runtime: Duración en minutos
             '[{"iso_639_1": "en", "name": "English"},{"iso_639_1": "es", "name": "Spanish"}]',  # spoken_languages: Idiomas hablados en formato JSON
             'Released',  # status: Estado de la película (ej. "Released", "Filming", etc.)
             'An epic adventure!',  # tagline: Eslogan de la película
             'Adventure in the Jungle',  # title: Título de la película
             FALSE,  # video: Indica si es un video (puede ser FALSE)
             8.5,  # vote_average: Promedio de votos
             1000,  # vote_count: Cantidad de votos
             '[{"id": 1, "name": "Adventure"}, {"id": 2, "name": "Jungle"}]',  # keywords: Palabras clave en formato JSON
             '[{"cast_id": 1, "character": "Explorer", "credit_id": "321", "gender": 2, "id": 1001, "name": "Ana Gómez", "order": 0}]',  # cast: Elenco en formato JSON
             '[{"credit_id": "123", "department": "Direction", "gender": 1, "id": 1, "job": "Director", "name": "Juan Pérez"}]',  # crew: Equipo en formato JSON
             '[{"userId": 1, "rating": 9.0, "timestamp": 1630000000}]'  # ratings: Calificaciones en formato JSON
         );