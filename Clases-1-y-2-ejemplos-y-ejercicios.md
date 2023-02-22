# Ejemplos de consultas o querys

```sql
SELECT * 
FROM mombre_tabla;	

SELECT * 
FROM public.localidades 
WHERE id = 255;

SELECT * 
FROM localidades 
WHERE 
nombre ilike '%uen%';

-- esto es un comentario

UPDATE nombre_tabla set nombre_de_campo = valor;

-- modifica campo por valor en tabla 

SELECT cosas, funcion_de_agregacion(parte_de_cosas) 
FROM correlacion 
WHERE condicion 
GROUP BY parte_de_cosas 
ORDER BY una_manera_de_ordenar_cosas

```

[Ejemplo en la vida real](https://gitlab.indec.gob.ar/proyecto-mandarina/mandarina/issues/506#note_32666)

[Ejemplo de Select algo](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo)

[Ejemplo de select algo from relacion](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo-from-relacion) 

[Ejemplo select algo from relación where condición](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo-from-relacion-where-condicion)

[Ejemplo de SELECT algo, funcion_de_agregacion(algo) FROM relacion WHERE condicion GROUP BY algo HAVING condicion_de_agregacion ORDER BY algo](https://github.com/hernan-alperin/cursos/wiki/clase-ma-2022-12-06#select-algo-funcion_de_agregacionalgo-from-relacion-where-condicion-group-by-algo-having-condicion_de_agregacion-order-by-algo)

[Ésto sí, es en la vida real](https://github.com/hernan-alperin/cursos/wiki/clase1-NotasFer#ejemplos-de-expresiones)


## Cómo conectar a la base del curso con PSQL

### desde una consola o terminal 
 
```
psql -U xxxxxxx -h xxx.xxx.xxx.xx geoestadistica_curso4
```

Donde el usuario `xxxxxxx` 
pide al sistema (a través del shell en una consola o terminal)
conectarse
a la DB `geoestadistica_curso4`
servido por el DB server (anfitrión)
que se encuentra en el ip `xxx.xxx.xxx.xx`


## Guía paso a paso 
### para conectar desde QGIS a la Base de Datos Espacial del Censo

extraído de [Modulo1-Taller-QGIS.docx creado por @vheredia](https://github.com/hernan-alperin/cursos/files/10755980/Modulo1-Taller-QGIS.docx) :bulb:

En primer lugar se debe tener iniciada sesión VPN con usuario INDEC del Active Directory.
Este es el mismo que el de su mail de indec y de las estaciones de trabajo presenciales,
con la misma contraseña.

![image](https://user-images.githubusercontent.com/49166171/219780182-5e47a207-8588-4292-9c3c-b96d75be91fa.png)
![imagen](https://user-images.githubusercontent.com/49166171/220739612-067849c8-b089-418c-9e28-0a4437b01799.png)


1. Desde la herramienta QGIS, 
verificamos que la Barra de Herramientas “**Administrar capas**” esté cargada por defecto.

Si no lo estuviera, 
la cargamos desde el Menú “**Ver**” en la parte superior del ámbito de trabajo. 
Seleccionar del listado desplegable  ”**Barra de herramientas**”, 
y verificar que este tildada la casilla de verificación de **administrar capas**.  

![image](https://user-images.githubusercontent.com/49166171/219765029-a641d4a2-7fae-475d-8a3f-f11a963ab8bc.png)

<acá tenemos que poner texto>  
<ver cómo displayea>

![image](https://user-images.githubusercontent.com/49166171/219765291-e1f49862-dc3c-40d5-937f-b2e7e119c013.png)


2. Vamos a crear la conexión a la BD de nuestro servidor de producción.

Identificar el icono “**Añadir capas PostGis**” (_Elefante_), y 
hacer click sobre él.
Seleccionar “**añadir capas PostGis**” 
(_esta opción nos permite crear una nueva conexión a una BD_).
En la ventana emergente, 
seleccionar la opción “**Nueva**” 
para crear la nueva conexión.

![image](https://user-images.githubusercontent.com/49166171/219766818-ba4798ed-fb00-45d8-8023-66868c485c66.png) 

![image](https://user-images.githubusercontent.com/49166171/219766857-e1e15fe6-20c8-4324-bd7a-b0c96ae8d6fe.png)

3. En el siguiente paso vamos a definir los parámetros solicitados en la ventana emergente.

Es muy importante saber que cada palabra 
deberá estar escrita respetando Mayúsculas y minúsculas.

![imagen](https://user-images.githubusercontent.com/49166171/220740928-085bd33e-28fd-4dde-bf48-ba966c5b9254.png)


![image](https://user-images.githubusercontent.com/49166171/219767597-9bca9e96-9729-4169-abf4-027f9953048d.png)

 - **Nombre**: Establecemos un nombre que defina o describa la conexión, 
es de libre elección del usuario.
 - **Servicio**: Lo dejaremos en blanco. 
El parámetro Servicio permite especificar un archivo de conexión, 
que contiene los parámetros necesarios para acceder a una determinada base de datos. 
Si emplearemos este archivo podríamos omitir la entrada de puerto, usuario o contraseña.
En esta ocasión lo dejamos en blanco.
 - **Anfitrion**: el nombre del servidor o el número IP. 
Para nuestra conexión el número es **172.26.68.222**
 - **Puerto**: **5432**.
 - **Base de datos**: Nombre de la base de datos donde tenemos las capas 
que queremos añadir a QGIS. 
Para nuestra conexión el nombre de la BD es **PRODSEG**.

En el apartado Autenticación debemos, vamos a la pestaña **Básica** 
donde es necesario introducir el nombre de usuario y contraseña. 
Los mismos corresponden a los datos de ingreso de al correo INDEC, el mismo de acceso a la VPN.

Se completarán los datos de usuario y contraseña sin tildar las casillas de verificación y 
luego se verificará la conexión, haciendo clic en el botón “**Probar conexión**”.

**Aclaración importante a tener muy en cuenta!!!! 
No se guardará el nombre de usuario ni la clave de acceso.**

4. Si la conexión fue exitosa nos aparecerá un mensaje con la frase que muestra la siguiente imagen.
![imagen](https://user-images.githubusercontent.com/49166171/220741350-9a20725c-af62-4cea-9533-131f5a34709d.png)

5. Vamos a verificar a continuación que la Barra de Herramientas “**Base de Datos**” está cargada. 
Si no estuviera recuerde que desde el Menú “**Ver**” en la parte superior del ámbito de trabajo, 
“**Barras de herramientas**” se puede seleccionar del listado desplegable ”**Base de Datos**”.

![image](https://user-images.githubusercontent.com/49166171/219777092-674de1f7-6f37-40e8-827e-f6b70132fe72.png)

6. En QGIS, el icono que representa la herramienta de Base de Datos se muestra como la imagen siguiente.
![image](https://user-images.githubusercontent.com/49166171/219777393-39c3fb65-333f-4bca-8846-3de2bd4e5ced.png)

7. Haciendo doble clic sobre el icono, se desplegará una ventana emergente 
como muestra la imagen a continuación, donde podemos visualizar 
todos los esquemas creados para el Censo2022, y 
dentro de cada uno de ellos sus respectivas tablas y vistas.

![imagen](https://user-images.githubusercontent.com/49166171/220742524-76790d82-caac-4e5a-9345-ea9a2020f2ef.png)


8. en adelante, visualización 

## Tarea. 

### jitsi

Graben entre 30 segundos y 2 minutos de una reunión con los miembros de su grupo
donde muestren cómo usan las herramientas de la plataforma.

### git (gitlab.indec.gob.ar) markdown

Escriba un issue en el Proyecto del curso usando lo que aprendió en esta clase.

### QGIS

Siga el paso a paso y 
extraiga las tablas que se formaron con la carga de la c1, la e00 y la pxrad
de una localidad de su provincia o provincia a elección.

## Lenguajes. Léxico y Sintaxis. 




