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

* **Elija un usuario o ingrese el nombre de usuarios y muestre a que grupos
pertenece:** Mostrar grupos usuario es una función que nos permite solicitar el nombre de
un usuario y muestra los grupos a los que pertenece. Utilice el comando **id -nG** para listar
los grupos si es que el usuario existe, de lo contrario, esta le informa que no se encuentra
registrado.

`mostrar_grupos_usuario() {
    read -p "Ingrese el nombre del usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Grupos del usuario $usuario:"
        id -nG "$usuario"
    else
        echo "Error: El usuario '$usuario' no existe."
    fi
}`

* **Elija un grupo o ingrese el nombre de grupo y muestre los usuarios de ese
grupo:** Lo que hace esta función es que solicita el nombre de un grupo y muestra los usuarios
que le pertenecen a él. Se utiliza **getent group** para obtener la información de grupo y el
comando **cut** para extraer los nombres de los usuarios y si el grupo no existe, se informa al
usuario.

`mostrar_usuarios_grupo() {
    read -p "Ingrese el nombre del grupo: " grupo
    if getent group "$grupo" &>/dev/null; then
        echo "Usuarios en el grupo $grupo:"
        getent group "$grupo" | cut -d: -f4
    else
        echo "Error: El grupo '$grupo' no existe."
    fi
}`

* **Mostrar todo la información disponible respecto a un usuario:** Para mostrar la
información del usuario, utilizamos comandos como: **id -nG** que nos muestra los grupos a los
que pertenece, **who** para ver la terminal que se está utilizando actualmente, **ls -ld** para ver
los permisos de mi directorio personal y **passwd -S** para ver el estado de mi contraseña. De
lo contrario si el usuario no existe, nos mostrara un mensaje de error.

`mostrar_informacion_usuario() {
    read -p "Ingrese el nombre del usuario: " usuario
    if id "$usuario" &>/dev/null; then
        echo "Información del usuario $usuario:"
        echo "Grupos: $(id -nG "$usuario")"
        echo "Terminal: $(who | grep "$usuario" | awk '{print $2}' | uniq || echo "No hay terminal activa")"
        echo "Permisos de inicio: $(ls -l /home/$usuario 2>/dev/null | grep -e "^d" -e "^-" || echo "Sin información disponible")"
        echo "Contraseña configurada: $(sudo passwd -S "$usuario" | awk '{print $2}')"
    else
        echo "Error: El usuario '$usuario' no existe."
    fi
}`

* **Función para mostrar el menú y mostrar las opciones seleccionadas:** Muestra el
menú creado con toda la información de los usuarios, grupos, entre otros. Dependiendo de
la opción o el número seleccionado se ejecuta la función determinada, si la opción no es la
correcta, le pedirá que se repita de nuevo.

` 
while true; do

    echo "\nMenú Principal:"
    echo "1. Listar los usuarios existentes en el sistema"
    echo "2. Listar todos los grupos existen en el sistema"
    echo "3. Listar las terminales disponibles en el sistema"
    echo "4. Mostrar a qué grupos pertenece un usuario"
    echo "5. Mostrar los usuarios de un grupo"
    echo "6. Mostrar toda la información disponible respecto a un usuario"
    echo "7. Salir"
    read -p "Seleccione una opción: " opcion

    case $opcion in
        1)
            listar_usuarios
            ;;
        2)
            listar_grupos
            ;;
        3)
            listar_terminales
            ;;
        4)
            mostrar_grupos_usuario
            ;;
        5)
            mostrar_usuarios_grupo
            ;;
        6)
            mostrar_informacion_usuario
            ;;
        7)
            echo "Saliendo..."
            exit 0
            ;;
        *)
            echo "Opción no válida. Por favor, intente de nuevo."
            ;;
    esac

done

`

* Con el siguiente comando de **chmod** se le otorgarán permisos de ejecución al usuario.

`chmod +x menu.sh`

* Al ejecutar el siguiente comando, se abrirá nuestro menú.

`./menu.sh `