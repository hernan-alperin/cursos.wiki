
# Ejemplos de consultas o querys

[Ejemplo en la vida real](https://gitlab.indec.gob.ar/proyecto-mandarina/mandarina/issues/506#note_32666)

```sql
select * from nombre_tabla;

SELECT * FROM mombre_tabla;	

SELECT * FROM public.localidades WHERE id = 255;

SELECT * FROM localidades WHERE nombre ilike '%uen%';

UPDATE no_vacia set nombre_de_campo = valor;

--esto es comentario

UPDATE nombre_tabla set nombre_de_campo = valor;

--modifiar valor en tabla 

SELECT algo, SELECT algo FROM relacion. SELECT * FROM localidades

SELECT algo, funcion_de_agregacion(algo) FROM relacion WHERE condicion GROUP BY algo ORDER BY algo
```
[Ejemplo de Select algo](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo)

[Ejemplo de select algo from relacion](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo-from-relacion) 

[Ejemplo select algo from relación where condición](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo-from-relacion-where-condicion)

[Ejemplo de SELECT algo, funcion_de_agregacion(algo) FROM relacion WHERE condicion GROUP BY algo HAVING condicion_de_agregacion ORDER BY algo](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo-funcion_de_agregacionalgo-from-relacion-where-condicion-group-by-algo-having-condicion_de_agregacion-order-by-algo)

[Ésto sí, es en la vida real](https://github.com/hernan-alperin/cursos/wiki/clase1-NotasFer#ejemplos-de-expresiones)


## Ejemplo como conectar a la base del curso con PSQL

### desde una consola o terminal
 
```
psql -U edblanco -h 10.70.80.89 geoestadistica_curso4
````

Donde el usuario `edblanco` 
pide al sistema (en una consola o terminal)
conectarse
a la DB `geoestadistica_curso4`
servido por el DB server (anfitrión)
que se encuentra en ip `10.70.80.89`

### desde QGIS



## tarea. 

jitsi, git (gitlab.indec.gob.ar), QGIS

## Lenguajes. Léxico y Sintaxis. 




