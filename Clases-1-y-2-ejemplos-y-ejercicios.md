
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


## Guía paso a paso para la conexión desde Qgis a la Base de Datos Espacial del Censo (BD).

En primer lugar se debe tener sesion iniciada VPN con usuario INDEC asignado oportunamente
(imagen FortiClient)

1. Desde la herramienta QGIS, verificar que la Barra de Herramientas “**Administrar capas**” está cargada por defecto, si no lo estuviera la cargamos desde el Menú “**Ver**” en la parte superior del ámbito de trabajo, seleccionar del listado desplegable  ”**Barra de herramientas**”, y verificamos que este tildada la casilla de verificación de **administrar capas**  

![image](https://user-images.githubusercontent.com/49166171/219765029-a641d4a2-7fae-475d-8a3f-f11a963ab8bc.png)

![image](https://user-images.githubusercontent.com/49166171/219765291-e1f49862-dc3c-40d5-937f-b2e7e119c013.png)


2. Vamos a crear la conexión a la BD de nuestro servidor de producción.
Identificar el icono “**Añadir capas PostGis**” (_Elefante_), hacer click sobre el icono, seleccionar “**añadir capas PostGis**” (_esta opción nos permite crear una nueva conexión a una BD_)
En la ventana emergente seleccionar la opción “**Nueva**”,  para crear la nueva conexión.

![image](https://user-images.githubusercontent.com/49166171/219766818-ba4798ed-fb00-45d8-8023-66868c485c66.png) 
![image](https://user-images.githubusercontent.com/49166171/219766857-e1e15fe6-20c8-4324-bd7a-b0c96ae8d6fe.png)

3. En el siguiente paso vamos a definir los parámetros solicitados en la ventana emergente, es muy importante saber que cada palabra deberá estar escrita respetando Mayúsculas y Minúsculas.

![image](https://user-images.githubusercontent.com/49166171/219767550-70cc7bd5-90bf-469f-82ca-e52f160c6632.png) 
![image](https://user-images.githubusercontent.com/49166171/219767597-9bca9e96-9729-4169-abf4-027f9953048d.png)

4. 
## tarea. 

jitsi, git (gitlab.indec.gob.ar), QGIS

## Lenguajes. Léxico y Sintaxis. 




