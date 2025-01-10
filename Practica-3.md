``# PRACTICA-3
# Resumen 
— Este documento presenta las evidencias y resultados de la ejecuci´on de la pr´actica n´umero 3 en donde creamos
un script en Bash con un men´u interactivo para gestionar y consultar informaci´on del sistema. El script permite listar
usuarios, grupos y terminales; consultar los grupos de un usuario o los usuarios de un grupo; y obtener informaci´on detallada
sobre un usuario, como permisos, terminales y estado de la contrase˜na. Incluye validaciones para asegurar que los usuarios
o grupos ingresados existan, mostrando mensajes de error si no es as´ı. El ejercicio ayud´o a reforzar conocimientos sobre
Bash, manejo de datos del sistema y validaci´on de entradas, destacando la importancia del uso y el manejo de errores en
herramientas interactivas.

# Introducción
En esta pr´actica, se cre´o un script en Bash dise˜nado para facilitar la gesti´on y consulta de
informaci´on b´asica del sistema operativo mediante un men´u interactivo. El prop´osito principal fue
reforzar habilidades en programaci´on de scripts y entender mejor c´omo se administran usuarios,
grupos y terminales en un entorno Linux por medio del sistema operativo de CentOS 9.
El script permite realizar tareas comunes, como listar los usuarios, grupos y terminales disponibles, adem´as de consultar detalles espec´ıficos de un usuario o un grupo, como permisos y
asociaciones. Para garantizar un funcionamiento eficiente, se incluyeron validaciones que verifican
si los datos ingresados, como nombres de usuarios o grupos, existen realmente. En caso de error,
se muestran mensajes claros para orientar al usuario.
Esta pr´actica no solo sirvi´o para aprender a usar comandos del sistema y estructuras b´asicas
de Bash, sino tambi´en para desarrollar buenas pr´acticas, como crear interfaces f´aciles de usar,
manejar errores correctamente y mantener el c´odigo ordenado y comprensible.

# Objetivos

## Objetivo general
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
## Objetivos Especificos
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.

# Desarrollo
**Generar script en bash**
* Para crear un script en Bash, lo primero que debemos hacer es generar un archivo de texto y editarlo con nano, dándole el nombre menu.sh.
* **Listar los usuarios existentes en el sistema:** Esta función tiene como objetivo listar
todos los usuarios que se encuentren registrados en el sistema.

`listar_usuarios() {
    echo "Usuarios en el sistema:"
    cut -d: -f1 /etc/passwd
}`

* **Listar todos los grupos existen en el sistema:** La función de listar grupos imprime
los nombres de todos los grupos registrados en el sistema, extrayéndolos del archivo
**/etc/group** con el comando **cut** que selecciona la primera columna delimitada por **:**.

`listar_grupos() {
    echo "Grupos en el sistema:"
    cut -d: -f1 /etc/group
}`

* **Listar las terminales disponibles en el sistema:** La función listar terminales muestra
las terminales activas disponibles en el sistema, listando los contenidos del directorio
**/dev/pts** mediante el comando **ls**.

`listar_terminales() {
    echo "Terminales disponibles:"
    ls /dev/pts
}`