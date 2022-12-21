# Tipos de datos

## Numéricos
permiten hacer operaciones y funciones numéricas.
  
Ej: 

1+1 

Sqrt(2)

Exp(1)

Tipos de números: Integer, decimal, float
Tipos 
Ej:  
select 3::float/2;  (:: casting, indica que tome lo que precede con el tipo de dato float)       

## De Caracter
Permiten trabajar con caracteres. Ejemplo: Concatenar, extraer partes de una cadena. Aplicar funciones de similitud (que tan parecidas son dos cadenas de caracteres).
Ej: ‘340077010’ ‘Av. San Martín'  

Tipos de caracteres: Char(2), varchar(8), text

## Booleanos 

Son para las expresiones que son condiciones, que están luego de un `WHERE` o un `HAVING`

Ej: `true` o `false`
 
Para todos los tipos de datos hay una constante que es NULL, que representa el desconocimiento del dato.

# Creación de una tabla y definición de su estructura

~~~
CREATE TABLE vacia ();
ALTER TABLE vacia ADD COLUMN valor_entero integer;
ALTER TABLE vacia RENAME TO ya_con_un_campo;

SELECT * FROM ya_con_un_campo;
~~~

Otra forma de hacer lo mismo

`CREATE TABLE no_vacia (un_campo text, nombre varchar(50), superficie float);`
