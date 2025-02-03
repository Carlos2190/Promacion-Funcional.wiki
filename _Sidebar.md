**LIMPIEZA DE DATOS**


```sql

###COPIA DE LA ORIGNAL###
USE COMPLETE_MOVIES;
DROP TABLE IF EXISTS Complete_1;
CREATE TABLE Complete_1 LIKE complete.pi_movies_complete_bpic;
INSERT INTO Complete_1 SELECT * FROM complete.pi_movies_complete_bpic;
########################

#####################
#######GENRES########
#####################

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET genres = REPLACE(genres, '''', '"')
WHERE genres LIKE '%''%' AND JSON_VALID(genres) = 0 ;

#ELIMINA DEL FINAL LOS QUE TENGAN } | }, |, {
UPDATE Complete_1
SET genres =
        CASE
            WHEN genres LIKE '%},' THEN LEFT(genres, CHAR_LENGTH(genres) - 2)
            WHEN genres LIKE '%}' THEN LEFT(genres, CHAR_LENGTH(genres) - 1)
            WHEN genres LIKE '%, {' THEN LEFT(genres, CHAR_LENGTH(genres) - 4)
            ELSE genres
            END
WHERE genres LIKE '%},' OR genres LIKE '%}' OR genres LIKE '%, {';

#AGREGA " PERO SOLO CUANDO NO HAYA (") (}) (]) (l)
UPDATE Complete_1
SET genres = CONCAT(genres, '"')
WHERE genres NOT LIKE '%"'
  AND genres NOT LIKE '%}'
  AND genres NOT LIKE '%]'
  AND JSON_VALID(genres) = 0;

#AGREGA }] AL FINAL MIENTRAS QUE FINAL NO ESTE }]
UPDATE Complete_1
SET genres = CONCAT(genres, '}]')
WHERE JSON_VALID(genres) = 0 AND genres NOT LIKE '%}]';

#ELIMINA DATO IMCOMPLETO
UPDATE complete_1
SET genres = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(genres, '}, {"id"}]', '}]'), '}, {"id":"}]' , '}]'), '}, {"id": 5"}]' , '}]'),
'}, {"id": 1"}]' , '}]'), '}, {"id": 107"}]' , '}]'), '}, {"id": 10"}]' , '}]')
WHERE JSON_VALID(genres) = 0;

# VERIFICAR LOS JSON
SELECT id, genres, JSON_VALID(genres) AS is_valid_json
FROM Complete_1
WHERE JSON_VALID(genres) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS genres_complete;
CREATE TABLE genres_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.id AS id_genre,
    sm.name AS name_genre
FROM
    Complete_1 s,
    JSON_TABLE(s.genres,
               '$[*]' COLUMNS (
                   id VARCHAR(255) PATH '$.id',
                   name VARCHAR(255) PATH '$.name')) AS sm;


####################
##spoken_languages##
####################

#REMPLAZA EL None POR null
UPDATE Complete_1
SET spoken_languages = REPLACE(spoken_languages, 'None', 'null');

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET spoken_languages = REPLACE(spoken_languages, '''', '"')
WHERE spoken_languages LIKE '%''%' AND JSON_VALID(spoken_languages) = 0 ;

#Elimina del final las que tenga }, { | }, | } | }, {"
UPDATE Complete_1
SET spoken_languages =
        CASE
            WHEN spoken_languages LIKE '%}, {' THEN LEFT(spoken_languages, CHAR_LENGTH(spoken_languages) - 4)
            WHEN spoken_languages LIKE '%},' THEN LEFT(spoken_languages, CHAR_LENGTH(spoken_languages) - 2)
            WHEN spoken_languages LIKE '%}' THEN LEFT(spoken_languages, CHAR_LENGTH(spoken_languages) - 1)
            WHEN spoken_languages LIKE '%}, {"' THEN LEFT(spoken_languages, CHAR_LENGTH(spoken_languages) - 5)
            ELSE spoken_languages
            END
WHERE spoken_languages LIKE '%}, {' OR spoken_languages LIKE '%},' OR spoken_languages LIKE '%}' OR spoken_languages LIKE '%}, {"';

#REMPLAZA \ POR ' '
UPDATE Complete_1
SET spoken_languages = REPLACE(spoken_languages, '\\', '')
WHERE JSON_VALID(spoken_languages) = 0;

#AGREGA " PERO SOLO CUANDO NO HAYA (") (}) (]) (l)
UPDATE Complete_1
SET spoken_languages = CONCAT(spoken_languages, '"')
WHERE spoken_languages NOT LIKE '%"'
  AND spoken_languages NOT LIKE '%}'
  AND spoken_languages NOT LIKE '%]'
  AND JSON_VALID(spoken_languages) = 0;

#AGREGA }] AL FINAL MIENTRAS QUE FINAL NO ESTE }]
UPDATE Complete_1
SET spoken_languages = CONCAT(spoken_languages, '}]')
WHERE JSON_VALID(spoken_languages) = 0 AND spoken_languages NOT LIKE '%}]';

#ELIMINA DATO IMCOMPLETO
UPDATE complete_1
SET spoken_languages = REPLACE(REPLACE(REPLACE(REPLACE(spoken_languages, '}, {"iso_"}]', '}]'), '}, {"i"}]' , '}]'),
'}, {"iso_639_1": "sh", "name": ""}, {"iso"}]' , '}]'), '}, {"iso"}]', '}]')
WHERE JSON_VALID(spoken_languages) = 0;

# VERIFICAR LOS JSON
SELECT id, spoken_languages
FROM Complete_1
WHERE JSON_VALID( spoken_languages) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS spoken_languages_complete;
CREATE TABLE spoken_languages_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.iso_639_1 AS iso_639_1_spoken_languages,
    sm.name AS name_spoken_languages
FROM
    complete_1 s,
    JSON_TABLE(s.spoken_languages,
               '$[*]' COLUMNS (
                   iso_639_1 VARCHAR(255) PATH '$.iso_639_1',
                   name VARCHAR(255) PATH '$.name')) AS sm;

########################
##production_companies##
########################

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET production_companies = REPLACE(production_companies, '''', '"')
WHERE production_companies LIKE '%''%' AND JSON_VALID(production_companies) = 0 ;

#REMPLAZA A LAS " " BIEN FORMADAS POR =
UPDATE complete_1
SET production_companies = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(production_companies, ', "', ', ='), '{"', '{='), '": "', '=: ='), '": ', '=: '), '", ', '=, '), '"}', '=}')
WHERE JSON_VALID(production_companies) = 0;

#REMPLAZA LAS " POR ' '
UPDATE complete_1
SET production_companies = REPLACE(production_companies, '"', '')
WHERE JSON_VALID(production_companies) = 0;

#REMPLAZA EL = POR "
UPDATE complete_1
SET production_companies = REPLACE(production_companies, '=', '"')
WHERE JSON_VALID(production_companies) = 0;

#AGREGA }] Y ELIMINA /
UPDATE complete_1
SET production_companies = REPLACE(production_companies, '"Cinematograph A/S", "id": 536', '"Cinematograph AS", "id": 536}]')
WHERE JSON_VALID(production_companies) = 0;

# VERIFICAR LOS JSON
SELECT id, production_companies, JSON_VALID(production_companies) AS is_valid_json
FROM Complete_1
WHERE JSON_VALID( production_companies) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS production_companies_complete;
CREATE TABLE production_companies_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.id AS id_production_companies,
    sm.name AS name_production_companies
FROM
    Complete_1 s,
    JSON_TABLE(s.production_companies,
               '$[*]' COLUMNS (
                   id INT PATH '$.id',
                   name VARCHAR(255) PATH '$.name')) AS sm;


########################
##production_countries##
########################

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET production_countries = REPLACE(production_countries, '''', '"')
WHERE production_countries LIKE '%''%' AND JSON_VALID(production_countries) = 0 ;

#ELIMINA DEL FINAL LAS QUE TENGA } | }, |, {
UPDATE Complete_1
SET production_countries =
        CASE
            WHEN production_countries LIKE '%},' THEN LEFT(production_countries, CHAR_LENGTH(production_countries) - 2)
            WHEN production_countries LIKE '%}' THEN LEFT(production_countries, CHAR_LENGTH(production_countries) - 1)
            WHEN production_countries LIKE '%, {' THEN LEFT(production_countries, CHAR_LENGTH(production_countries) - 4)
            ELSE production_countries
            END
WHERE production_countries LIKE '%},' OR production_countries LIKE '%}' OR production_countries LIKE '%, {';

#AGREGA " PERO SOLO CUANDO NO HAYA (") (}) (]) (l)
UPDATE Complete_1
SET production_countries = CONCAT(production_countries, '"')
WHERE production_countries NOT LIKE '%"'
  AND production_countries NOT LIKE '%}'
  AND production_countries NOT LIKE '%]'
  AND JSON_VALID(production_countries) = 0;

#AGREGA }] AL FINAL MIENTRAS QUE FINAL NO ESTE }]
UPDATE Complete_1
SET production_countries = CONCAT(production_countries, '}]')
WHERE JSON_VALID(production_countries) = 0 AND production_countries NOT LIKE '%}]';

#ELIMINA DATO IMCOMPLETO
UPDATE complete_1
SET production_countries = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(production_countries, '}, {"iso_3166_1"}]', '}]'), '}, {"iso_316"}]' , '}]'),
'}, {"iso_3"}]' , '}]'), '}, {"iso"}]', '}]'), '}, {"iso_31"}]' , '}]')
WHERE JSON_VALID(production_countries) = 0;

#COMPLETA DATOS
UPDATE complete_1
SET production_countries = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(
production_countries, '"BE", "na"}]', '"BE", "name": "Belgium"}]'),'"FR", "n"}]', '"FR", "name": "France"}]'),
'"NL","}]' , '"NL", "name": "Netherlands"}]'), '"GB", "name"}]' , '"GB", "name": "United Kingdom"}]'),
'"US", "na"}]' , '"US", "name": "United States"}]'), '"DE","}]' , '"DE","name": "Germany"}]'), '"DE", "na"}]' , '"DE", "name": "Germany"}]'),
'"JP","}]', '"JP","name": "Japan"}]'), '"NL", "nam"}]', '"NL", "name": "Netherlands"}]'), '"GB","}]', '"GB", "name": "United Kingdom"}]'),
'"US", "}]' , '"US", "name": "United States"}]'), '"ES", "nam"}]' , '"ES", "name": "Spain"}]')
WHERE JSON_VALID(production_countries) = 0;

#ELIMINA " MAL FORMADA
UPDATE complete_1
SET production_countries = REPLACE(production_countries, '"Lao People"s Democratic Republic"', '"Lao Peoples Democratic Republic"')
WHERE JSON_VALID(production_countries) = 0;

# VERIFICAR LOS JSON
SELECT id, production_countries, JSON_VALID(production_countries) AS is_valid_json
FROM Complete_1
WHERE JSON_VALID( production_countries) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS production_countries_complete;
CREATE TABLE production_countries_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.iso_3166_1 AS iso_3166_1_production_countries,
    sm.name AS name_production_countries
FROM
    Complete_1 s,
    JSON_TABLE(s.production_countries,
               '$[*]' COLUMNS (
                   iso_3166_1 VARCHAR(25) PATH '$.iso_3166_1',
                   name VARCHAR(255) PATH '$.name')) AS sm;


############
##keywords##
############

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET keywords = REPLACE(keywords, '''', '"')
WHERE keywords LIKE '%''%' AND JSON_VALID(keywords) = 0 ;

#REMPLAZA A LAS " " BIEN FORMADAS POR =
UPDATE Complete_1
SET keywords = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(keywords, ', "', ', ='), '{"', '{='), '": "', '=: ='), '": ', '=: '), '", ', '=, '), '"}', '=}')
WHERE JSON_VALID(keywords) = 0;

#REMPLAZA LAS " POR ' '
UPDATE Complete_1
SET keywords = REPLACE(keywords, '"', '')
WHERE JSON_VALID(keywords) = 0;

#REMPLAZA EL = POR "
UPDATE Complete_1
SET keywords = REPLACE(keywords, '=', '"')
WHERE JSON_VALID(keywords) = 0;

#REMPLAZA EL \ POR -
UPDATE Complete_1
SET keywords = REPLACE(keywords, '\\', '-')
WHERE JSON_VALID(keywords) = 0;

#AGREGA "}]
UPDATE Complete_1
SET keywords = REPLACE(keywords, '211703, "name": "death', '211703, "name": "death"}]')
WHERE JSON_VALID(keywords) = 0;

# VERIFICAR LOS JSON
SELECT id, keywords, JSON_VALID(keywords) AS palabraclave
from Complete_1
WHERE JSON_VALID(keywords) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS keywords_complete;
CREATE TABLE keywords_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.id AS id_keywords,
    sm.name AS name_keywords
FROM
    Complete_1 s,
    JSON_TABLE(s.keywords,
               '$[*]' COLUMNS (
                   id VARCHAR(255) PATH '$.id',
                   name VARCHAR(255) PATH '$.name')) AS sm;

########
##crew##
########

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET crew = REPLACE(crew, '''', '"')
WHERE crew LIKE '%''%' AND JSON_VALID(crew) = 0 ;

#REMPLAZA EL None POR null
UPDATE Complete_1
SET crew = REPLACE(crew, 'None', 'null');

#REMPLAZA A LAS " " BIEN FORMADAS POR =
UPDATE Complete_1
SET crew = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(crew, ', "', ', ='), '{"', '{='), '": "', '=: ='), '": ', '=: '), '", ', '=, '), '"}', '=}')
WHERE JSON_VALID(crew) = 0;

#REMPLAZA LAS " POR ' '
UPDATE Complete_1
SET crew = REPLACE(crew, '"', '')
WHERE JSON_VALID(crew) = 0;

#REMPLAZA EL = POR "
UPDATE Complete_1
SET crew = REPLACE(crew, '=', '"')
WHERE JSON_VALID(crew) = 0;

#AGREGA " PERO SOLO CUANDO NO HAYA (") (}) (]) (l)
UPDATE Complete_1
SET crew = CONCAT(crew, '"')
WHERE crew NOT LIKE '%"'
  AND crew NOT LIKE '%}'
  AND crew NOT LIKE '%]'
  AND JSON_VALID(crew) = 0;

#AGREGA }] AL FINAL MIENTRAS QUE AL FINAL NO ESTE }]
UPDATE Complete_1
SET crew = CONCAT(crew, '}]')
WHERE JSON_VALID(crew) = 0 AND crew NOT LIKE '%}]';

#ELIMINA DATO IMCOMPLETO
UPDATE Complete_1
SET crew = REPLACE(crew, '}, {"credit_id": "56817c77c3a3684be9010a6b", "departme"}]', '}]')
WHERE JSON_VALID(crew) = 0;

# VERIFICAR LOS JSON
SELECT id, crew, JSON_VALID(crew) AS crew
from Complete_1
WHERE JSON_VALID(crew) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS crew_complete;
CREATE TABLE crew_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.credit_id AS credit_id_crew,
    sm.`department` AS department_crew,
    sm.gender AS gender_crew,
    sm.id AS id_crew,
    sm.job AS job_crew,
    sm.name AS name_crew,
    sm.profile_path AS profile_path_crew
FROM
    Complete_1 s,
    JSON_TABLE(
            s.crew,
            '$[*]' COLUMNS (
                credit_id VARCHAR(100) PATH '$.credit_id',
                `department` VARCHAR(100) PATH '$.department',
                gender INT PATH '$.gender',
                id INT PATH '$.id',
                job VARCHAR(100) PATH '$.job',
                name VARCHAR(100) PATH '$.name',
                profile_path VARCHAR(100) PATH '$.profile_path')) AS sm;

########
##cast##
########

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET cast = REPLACE(cast, '''', '"')
WHERE cast LIKE '%''%' AND JSON_VALID(cast) = 0 ;

#REMPLAZA None POR null
UPDATE Complete_1
SET cast = REPLACE(cast, 'None', 'null');

#BUSCA / Y LO REMPLAZA POR ' '
UPDATE Complete_1
SET cast = REPLACE(cast, '/', '')
WHERE JSON_VALID(cast) = 0;

#BUSCA \ Y LO REMPLAZA POR ' '
UPDATE Complete_1
SET cast = REPLACE(cast, '\\', '')
WHERE JSON_VALID(cast) = 0;

#REMPLAZA A LAS " " BIEN FORMADAS POR =
UPDATE Complete_1
SET cast = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(cast, ', "', ', ='), '{"', '{='), '": "', '=: ='), '": ', '=: '), '", ', '=, '), '"}', '=}')
WHERE JSON_VALID(cast) = 0;

#REMPLAZA LAS " POR ' '
UPDATE Complete_1
SET cast = REPLACE(cast, '"', '')
WHERE JSON_VALID(cast) = 0;

#REMPLAZA EL = POR "
UPDATE Complete_1
SET cast = REPLACE(cast, '=', '"')
WHERE JSON_VALID(cast) = 0;

#ELIMINA DEL FINAL LAS QUE TENGA }, | } |, {
UPDATE Complete_1
SET cast =
        CASE
            WHEN cast LIKE '%},' THEN LEFT(cast, CHAR_LENGTH(cast) - 2)
            WHEN cast LIKE '%}' THEN LEFT(cast, CHAR_LENGTH(cast) - 1)
            WHEN cast LIKE '%, {' THEN LEFT(cast, CHAR_LENGTH(cast) - 4)
            ELSE cast
            END
WHERE cast LIKE '%},' OR cast LIKE '%}' OR cast LIKE '%, {'  ;

#ELIMINA "" de 108512, 138022
UPDATE Complete_1
SET cast = REPLACE(REPLACE(cast, 'Author, "Last Battle', 'Author, Last Battle'), '"Chibi, "The' , '"Chibi, The')
WHERE JSON_VALID(cast) = 0;

#AGREGA " PERO SOLO CUANDO NO HAYA (") (}) (]) (l)
UPDATE Complete_1
SET cast = CONCAT(cast, '"')
WHERE cast NOT LIKE '%"'
  AND cast NOT LIKE '%}'
  AND cast NOT LIKE '%]'
  AND cast NOT LIKE '%l'
  AND JSON_VALID(cast) = 0;

#AGREGA }] AL FINAL MIENTRAS QUE AL FINAL NO ESTE }]
UPDATE Complete_1
SET cast = CONCAT(cast, '}]')
WHERE JSON_VALID(cast) = 0 AND cast NOT LIKE '%}]';

#COMPLETAR profile_path CON null EN : 2770, 240, 119675, 1116 , 27584, 2841
UPDATE Complete_1
SET cast = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(cast, ', "prof"}]', ', "profile_path": null}]'), ', "profile"}]', ', "profile_path": null}]'),
', "pr"}]', ', "profile_path": null}]'), '"order": 70, "}]' , '"order": 70, "profile_path": null }]'), '"order": 6"}]' , '"order": 6, "profile_path": null }]')
WHERE JSON_VALID(cast) = 0;

#ELIMINAR DATOS INCOMPLETOS
UPDATE Complete_1
SET cast = REPLACE(REPLACE(REPLACE(cast, '}, {"cast_id"}]', '}]'), ', {"cast_id": 29,"}]' , ']'), ', {"cast_id": 74, "character"}]' , ']')
WHERE JSON_VALID(cast) = 0;

#ELIMINAR DATOS INCOMPLETOS
UPDATE Complete_1
SET cast = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(cast,
', {"cast_id": 110, "character": "Maitre d Hector", "credit_id": "567aec0ac3a3684be9000276", "gender": 0, "id": 1"}]', ']'),', {"cast_id": 108, "character": "Slave Girl", "credit_id": "539d3923c3a3683b3700295e", "gender": 0, "id": 1330772, "na"}]' , ']'),
', {"cast_id": 94, "character": "Reporter (uncredited)", "credit_id": "586b00f29251415d1c00012b", "gender": 2, "id": 961"}]' , ']'),', {"cast_id": 95, "character": "Additional Voices (voice) (uncredited)", "credit_id": "571d0603c3a3685ed500051b", "gender": 2, "id": 157626, "name": "Jan Rabson", "}]' , ']'),
', {"cast_id": 405, "character": "Mother", "credit_id": "5993d0c3925141542b00d992", "gender": 0,"}]' , ']'),', {"cast_id": 91, "character": "Bar Patron (uncredited)", "credit_id": "55ef118bc3a36871bf004d81", "gender": 0, "id": 128"}]' , ']'),
', {"cast_id": 89, "character"}]' , ']'),', {"cast_id": 79, "character": "Hannah", "credit_id"}]' , ']'),
', {"cast_id": 121, "character": "StormtrooperSnowtrooper", "credit_id": "586572f1c3a36852e0022d93", "gender": 0, "id": 1729657, "name": "Alan Austen", "orde"}]' , ']'),', {"cast_id": 84, "character": "Ewok", "credit_id": "54ec2648c3a3686d58000f2a", "gende"}]' , ']'),
', {"cast_id": 85, "character": "Bellhop (uncredited)", "credit_id": "55e3481ac3a36841910013d2", "gender": 0, "id": 170609, "name": "Ralph Reed", "order"}]' , ']'),', {"cast_id": 85, "character": "Pirate (uncredited)", "credit_id": "52fe4210c3a36847f8000ff7", "gender": 2, "id": 59215,"}]' , ']'),
', {"cast_id": 120, "character": "Bi-Plane Mechanic (uncredited)", "credit_id": "}]' , ']'),', {"cast_id": 222, "character": "TV Newscaster #1", "credit_id": "57817cf3c3a36873b8003455", "gender": 1, "id": 1647712, "name": "Sylvia Lopez", "or"}]' , ']'),
', {"cast_id": 77, "character": "High School Student", "credit_id": "58790ed8c3a36808e4000548", "gender": 0, "id": 557398, "name": "Jerry Reid", "order": 70,"}]' , ']'),', {"cast_id": 1074, "character": "Newlywed wife 2 (deleted scenes)", "credit_id": "52fe4562c3a368484e0573f5", "gender"}]' , ']')
WHERE JSON_VALID(cast) = 0;

# VERIFICAR LOS JSON
SELECT id, cast, JSON_VALID(cast) AS cast
from Complete_1
WHERE JSON_VALID(cast) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS cast_complete;
CREATE TABLE cast_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.cast_id AS cast_id_cast,
    sm.`character` AS character_cast,
    sm.credit_id AS credit_id_cast,
    sm.gender AS gender_cast,
    sm.id AS id_cast,
    sm.name AS name_cast,
    sm.order AS order_cast,
    sm.profile_path AS profile_path_cast
FROM
    Complete_1 s,
    JSON_TABLE(
            s.cast,
            '$[*]' COLUMNS (
                cast_id INT PATH '$.cast_id',
                `character` VARCHAR(100) PATH '$.character',
                credit_id VARCHAR(100) PATH '$.credit_id',
                gender INT PATH '$.gender',
                id INT PATH '$.id',
                name VARCHAR(100) PATH '$.name',
                `order` INT PATH '$.order',
                profile_path VARCHAR(100) PATH '$.profile_path')) AS sm;

###########
##ratings##
###########

# VERIFICAR LOS JSON
SELECT id, ratings, JSON_VALID(ratings) AS ratings
from Complete_1
WHERE JSON_VALID(ratings) = 0;

###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS ratings_complete;
CREATE TABLE ratings_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.userId AS userId,
    sm.rating AS rating,
    sm.timestamp AS timestamp
FROM
    Complete_1 s,
    JSON_TABLE(s.ratings,
               '$[*]' COLUMNS (
                   userId INT PATH '$.userId',
                   rating DOUBLE PATH '$.rating',
                   timestamp LONGTEXT PATH '$.timestamp')) AS sm;




#######################
#belongs_to_collection#
#######################

#REMPLAZA LAS '' POR " "
UPDATE Complete_1
SET belongs_to_collection = REPLACE(belongs_to_collection, '''', '"')
WHERE belongs_to_collection LIKE '%''%' AND JSON_VALID(belongs_to_collection) = 0 ;

#REMPLAZA EL None POR null
UPDATE Complete_1
SET belongs_to_collection = REPLACE(belongs_to_collection, 'None', 'null');

#REMPLAZA A LAS " " BIEN FORMADAS POR =
UPDATE complete_1
SET belongs_to_collection = REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(REPLACE(belongs_to_collection, ', "', ', ='), '{"', '{='), '": "', '=: ='), '": ', '=: '), '", ', '=, '), '"}', '=}')
WHERE JSON_VALID(belongs_to_collection) = 0;

#REMPLAZA LAS " POR ' '
UPDATE complete_1
SET belongs_to_collection = REPLACE(belongs_to_collection, '"', '')
WHERE JSON_VALID(belongs_to_collection) = 0;

#REMPLAZA EL = POR "
UPDATE complete_1
SET belongs_to_collection = REPLACE(belongs_to_collection, '=', '"')
WHERE JSON_VALID(belongs_to_collection) = 0;

#AGREGA AL INICIO [
UPDATE Complete_1
SET belongs_to_collection = CONCAT('[', belongs_to_collection)
WHERE belongs_to_collection NOT LIKE '[%';

#ELIMINA DEL FINAL LAS QUE TENGA }, | } |, {
UPDATE Complete_1
SET belongs_to_collection =
        CASE
            WHEN belongs_to_collection LIKE '%},' THEN LEFT(belongs_to_collection, CHAR_LENGTH(belongs_to_collection) - 2)
            WHEN belongs_to_collection LIKE '%}' THEN LEFT(belongs_to_collection, CHAR_LENGTH(belongs_to_collection) - 1)
            WHEN belongs_to_collection LIKE '%, {' THEN LEFT(belongs_to_collection, CHAR_LENGTH(belongs_to_collection) - 4)
            ELSE belongs_to_collection
            END
WHERE belongs_to_collection LIKE '%},' OR belongs_to_collection LIKE '%}' OR belongs_to_collection LIKE '%, {'  ;


#AGREGA " PERO SOLO CUANDO NO HAYA (") (}) (]) (l)
UPDATE Complete_1
SET belongs_to_collection = CONCAT(belongs_to_collection, '"')
WHERE belongs_to_collection NOT LIKE '%"'
  AND belongs_to_collection NOT LIKE '%}'
  AND belongs_to_collection NOT LIKE '%]'
  AND belongs_to_collection NOT LIKE '%l'
  AND JSON_VALID(belongs_to_collection) = 0;

#AGREGA }] AL FINAL MIENTRAS QUE AL FINAL NO ESTE }]
UPDATE Complete_1
SET belongs_to_collection = CONCAT(belongs_to_collection, '}]')
WHERE JSON_VALID(belongs_to_collection) = 0 AND belongs_to_collection NOT LIKE '%}]';


#AGREGA "
UPDATE Complete_1
SET belongs_to_collection = REPLACE(belongs_to_collection, '"/fWbparTMpxYDgutCf9LLl}]', '"/fWbparTMpxYDgutCf9LLl"}]')
WHERE JSON_VALID(belongs_to_collection) = 0;



# VERIFICAR LOS JSON
SELECT id, belongs_to_collection, JSON_VALID(belongs_to_collection) AS belongs_to_collection
FROM Complete_1
WHERE JSON_VALID(belongs_to_collection) = 0;


###################
#CREACION DE TABLA#
###################
DROP TABLE IF EXISTS belongs_to_collection_complete;
CREATE TABLE belongs_to_collection_complete AS
SELECT
    s.id AS ID_MOVIE,
    sm.id AS id_belongs_to_collection,
    sm.name AS name_belongs_to_collection,
    sm.poster_path AS poster_belongs_to_collection,
    sm.backdrop_path AS backdrop_path_belongs_to_collection
FROM
    Complete_1 s,
    JSON_TABLE(s.belongs_to_collection,
               '$[*]' COLUMNS (
                   id INT PATH '$.id',
                   name VARCHAR(100) PATH '$.name',
                   poster_path VARCHAR(100) PATH '$.poster_path',
                   backdrop_path VARCHAR(100) PATH '$.backdrop_path')) AS sm

WHERE JSON_VALID(belongs_to_collection) = 1;



#Cuenta el número total de películas en la tabla Complete_1.
SELECT COUNT(*) AS TotalMovies FROM Complete_1;

#Extrae el género y cuenta cuántas películas comparten ese género, agrupando los resultados por género.
SELECT JSON_UNQUOTE(JSON_EXTRACT(genres, '$[0].name')) AS Genre, COUNT(*) AS Count
FROM Complete_1
GROUP BY Genre;

#Selecciona los IDs y títulos de las películas que tienen "Spanish" como uno de los idiomas hablados.
SELECT id, title FROM Complete_1 WHERE spoken_languages LIKE '%English%';


#Selecciona los IDs y nombres de los actores de la tabla cast_complete para la película con ID_MOVIE = 100.
SELECT id_cast, name_cast FROM cast_complete WHERE ID_MOVIE = 100;

#Suma el presupuesto total de las películas en Complete_1, excluyendo los valores NULL.
SELECT SUM(budget) AS TotalBudget FROM Complete_1 WHERE budget IS NOT NULL;

#Selecciona los nombres de los actores, la ID de la compañía productora y el nombre del género,
#combinando datos de las tablas cast_complete, production_companies_complete y genres_complete usando JOIN,
#limitando el resultado a 10 entradas.
SELECT c.name_cast AS CastName, p.id_production_companies AS ProductionCompany, g.name_genre AS Genre
FROM cast_complete c
         JOIN production_companies_complete p ON c.ID_MOVIE = p.ID_MOVIE
         JOIN genres_complete g ON c.ID_MOVIE = g.ID_MOVIE
LIMIT 10;