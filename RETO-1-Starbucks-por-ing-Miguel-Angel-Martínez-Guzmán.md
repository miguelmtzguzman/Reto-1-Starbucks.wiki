Reto 1: Starbucks
1. Objetivos 🎯
Resolver este reto mediante la creación de bases de datos y generación de consultas
2. Requisitos 📋
Servidor MySQL o MongoDB instalado, puedes usar también los servidores que BEDU ha dispuesto para ti en este módulo.
De preferencia trabaja en equipos de no más de tres personas.
3. Desarrollo 🚀
Descarga la fuente de datos de los locales de Starbucks:

[directory.csv](https://github.com/beduExpert/A1-Introduccion-a-Bases-de-Datos-Santander2021/blob/experto/Sesion-08/Reto-01/datos/directory.csv)

Analiza los datos, limpia los datos en caso de ser necesario.

Elige MySQL o MongoDB y crea una base de datos para el conjunto de datos del reto.

Carga los datos en la base de datos que elegiste y revisa que éstos se muestren correctamente.

Usando la latitud y longitud de tu posición actual, encuenta el Starbucks más cercano. Para conocer tu posición actual puedes utilizar Google Maps para esto, sólo debes copiar los datos de la URL.

PASO 1.-PARA RESOLVER ESTE RETO CON MONGODB LO PRIMERO QUE HICE FUE IMPORTAR LA BASE DE DATOS COMO SE MUESTRA A CONTINUACIÓN 
[directory.csv](https://github.com/miguelmtzguzman/Reto-1-Starbucks/files/9905579/directory.csv)
 

![image](https://user-images.githubusercontent.com/14971476/199128404-f10bd34e-3d63-436a-8e4b-15972b9bf64e.png)

PASO2.- AGREGAMOS UN CAMPO GEORREFERENCIA POR MEDIO DE ADDFIELDS COMO SE MUESTRA A CONTINUACIÓN
****
![image](https://user-images.githubusercontent.com/14971476/199129580-fcf7a30a-f5c0-4568-b245-d0d780ce841e.png)

**PASO3.-EXPORTÉ EL RESULTADO COMO JSON PARA PODER UTILIZAR EL CAMPO AGREGADO "GEORREFERENCIA" --QUIZÁS ESTE PASO ME PODRIAN AYUDAR PARA HACERLO SIN ESTA EXPORTACIÓN Y AGREGARLO DIRECTAMENTE PARA PODER CREAR EL INCEX PARA EL CAMPO GEORREFERECNIA**

**ME ARROJÓ UN ERROR LA EXPORTACIÓN QUE DECIA QUE ALGUNOS LIBROS TENIAN DATOS NULOS QUE LO SOLUCIONE ASI:  **

![image](https://user-images.githubusercontent.com/14971476/199130185-9f17af33-09f6-4778-9d13-87231d78e729.png)

**PASO4.-ERROR DE LA EXPORTACION POR TENER DATOS NULOS**

![image](https://user-images.githubusercontent.com/14971476/199130322-e968d1b0-0565-4893-9cfa-da38d32b9d45.png)

**PASO 4.1-SE SOLUCIONA ELIMINANDO LOS DATOS NULOS**

{"Georreferencia.Coordenadas":null}y al resultado ponerle remove document --quitar documentos
![image](https://user-images.githubusercontent.com/14971476/199130419-87ec871c-734d-457c-831d-7f59927f2ad9.png)

**PASO5.- CON ESTO YA QUITAMOS LOS NULOS Y PODEMOS CREAR EL INDEX AL CAMPO GEORREFERENCIA.COORDENADAS DEL TIPO "2DSPHERE"**
![image](https://user-images.githubusercontent.com/14971476/199131038-1466036a-865e-4b7b-831c-b58b1ce7fa2d.png)


**PASO6.-UTILIZAMOS UNA AGREGACION  CON LA FUNCION $GEONEAR LA CUAL TIENE ALGUNOS PARAMETROS QUE SE DEBEN CONSIDERAR  COMO SE DESCRIBE A CONTINUACION:**
![image](https://user-images.githubusercontent.com/14971476/199131338-b329ab37-5b14-425a-a40d-3c11b610a28c.png)

**EL RESULTADO ARRROJA DOS STARBUCKS CERCA DE MI UBICACION EN OAXACA PERO UNA DE LAS DOS ESTA MAL POR QUE SOLO HAY UNO EN PLAZA PARQUE Y EL OTRO RESULTATO DICE QUE ES DE LA CIUDAD DE MEDEPEC CON LAS MISMAS GEORREFERECNIAS QUE LA DE OAXACA.**
**SALUDOS# # ******************









