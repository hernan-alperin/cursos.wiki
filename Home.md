# Propuesta de Programa del curso

clases semanales de 2h, 2 bloques de to minutos, más horas de consulta con cada grupo por fuera del horario de clases

## clase 1

- Presentaciones. Formación de grupos. Metodología híbrida.
- Entorno de trabajo. 
jitsi, 
git ([github.com](https://github.com/hernan-alperin/cursos/wiki), [gitlab.indec.gob.ar](http://gitlab.indec.gob.ar/)), 
QGIS
- Lenguajes. Léxico y Sintaxis. Markdown, SQL
- Tipos de datos. Tablas. Campos y Registros. Expresiones
#### Ejemplos y ejercicios 
-Probamos conectar a una BBDD
https://gitlab.indec.gob.ar/proyecto-mandarina/mandarina/wikis/home
métodos  (consola o interfaz gráfica)


## clase 2

- Bases de Datos. entidades y relaciones. esquemas, tablas, vistas, indices, ...
- Como se hizo la segmentación. ePPDDLLL. provincias, departamentos,
- localidades, fracciones, radios.
- SQL.

1. QUERYs.

SELECT algo, SELECT algo FROM relacion. SELECT * FROM localidades

SELECT algo FROM relacion WHERE condicion.

SELECT algo, funcion_de_agregacion(algo) FROM relacion WHERE condicion GROUP BY algo ORDER BY algo.

1. JOINs

3. UNIONs

## clase 3

- se continúan y aclaran los tópicos de la clase anterior.
- Expresion CASE WHEN esto THEN eso (otros) ELSE aquello END.
- Syntaxis WITH tabla_temporal as (SELECT ...) (, ...)

- CREATE algo, GRANT permisos ON algo TO alguien, DROP algo

- INSERT registro INTO tabla

- UPDATE tabla SET campo = nuevo_valor WHERE expresion

- DELETE FROM tabla WHERE expresion

- tipos de datos geográficos. proyecciones.
- Funciones de PostGIS. st_intersects, st_intersection, st_contains, st_buffee, st_transform y otras que sean necesarias

## clase 4

- Ejemplos más complejos que muestren el
- Estado actual de las Bases de Datos de la Coordinacion:
DEVSEG, UATSEG, PRODSEG, toto5,
geoestadística_cursoN

## clase 5

- Discusión y asignación de los trabajos finales a los grupos

Temas posibles
1. la pais
1. ProvBA
1. límites provinciales
1. formatos IDERA
1. issues de mandarina


