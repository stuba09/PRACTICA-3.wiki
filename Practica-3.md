# PRACTICA-3
### Nombres: Steven Tuba y Francisco Sarmiento
# Resumen 
En esta práctica, se desarrolló un script en Bash llamado menu.sh para gestionar usuarios, grupos y terminales en un sistema Linux. El script incluye varias funciones: listar usuarios y grupos, mostrar las terminales activas, y consultar los grupos de un usuario o los usuarios de un grupo. También permite obtener información detallada sobre un usuario, como sus grupos, terminal activa, permisos y estado de la contraseña. Para facilitar la administración, se utilizó el comando scp para transferir archivos CSV desde un sistema Windows a un servidor CentOS. En el servidor, se aplicaron herramientas como AWK para filtrar y organizar datos de eventos y usuarios del archivo CSV, generando un nuevo archivo con la información seleccionada. Este archivo fue luego transferido al sistema Windows utilizando WinSCP [2], un cliente gráfico para la transferencia de archivos. La práctica permitió reforzar conceptos de administración de sistemas, filtrado de datos y transferencia de archivos.

# Introducción
En esta práctica, se desarrolló un script en Bash con el objetivo de automatizar tareas comunes, como listar usuarios y grupos, revisar las terminales activas y obtener información detallada sobre los usuarios en un sistema Linux. Además, se exploraron métodos para transferir archivos entre sistemas operativos, utilizando scp y WinSCP para mover archivos entre un servidor CentOS y una máquina con Windows. También se emplearon comandos como AWK para filtrar y organizar datos de archivos CSV, generando reportes específicos sobre los eventos y usuarios. Esta experiencia no solo permitió optimizar tareas diarias, sino que también profundizó en técnicas esenciales para mejorar la administración y eficiencia del sistema. En resumen, la práctica mostró cómo la automatización puede simplificar y agilizar el trabajo en entornos de administración de servidores.

# Objetivos

## Objetivo general
* Desarrollar script en bash dentro del entorno de Linux para la automatización de tareas de procesamiento de texto y extracción de información del sistema.
## Objetivos Específicos
* Automatizar la extracción y visualización de información de texto mediante scripts.
* Evaluar un correcto funcionamiento de scripts desarrollados en bash aplicando criterios de adaptabilidad a cambios futuros.

# Desarrollo
**Generar script en bash**
* Para crear un script en Bash, lo primero que debemos hacer es generar un archivo de texto y editarlo con nano, dándole el nombre menu.sh.
* **Listar los usuarios existentes en el sistema:** Esta función tiene como objetivo listar
todos los usuarios que se encuentren registrados en el sistema.

`listar_usuarios() {`
    `echo "Usuarios en el sistema:"`
    `cut -d: -f1 /etc/passwd`
`}`

* **Listar todos los grupos existen en el sistema:** La función de listar grupos imprime
los nombres de todos los grupos registrados en el sistema, extrayéndolos del archivo
**/etc/group** con el comando **cut** que selecciona la primera columna delimitada por **:**.

`listar_grupos() {`
    `echo "Grupos en el sistema:"`
    `cut -d: -f1 /etc/group`
`}`

* **Listar las terminales disponibles en el sistema:** La función listar terminales muestra
las terminales activas disponibles en el sistema, listando los contenidos del directorio
**/dev/pts** mediante el comando **ls**.

`listar_terminales() {`
    `echo "Terminales disponibles:"`
    `ls /dev/pts`
`}`

* **Elija un usuario o ingrese el nombre de usuarios y muestre a que grupos
pertenece:** Mostrar grupos usuario es una función que nos permite solicitar el nombre de
un usuario y muestra los grupos a los que pertenece. Utilice el comando **id -nG** para listar
los grupos si es que el usuario existe, de lo contrario, esta le informa que no se encuentra
registrado.

`mostrar_grupos_usuario() {`
    `read -p "Ingrese el nombre del usuario: " usuario`
    `if id "$usuario" &>/dev/null; then`
        `echo "Grupos del usuario $usuario:"`
        `id -nG "$usuario"`
    `else`
        `echo "Error: El usuario '$usuario' no existe."`
    `fi`
`}`

* **Elija un grupo o ingrese el nombre de grupo y muestre los usuarios de ese
grupo:** Lo que hace esta función es que solicita el nombre de un grupo y muestra los usuarios
que le pertenecen a él. Se utiliza **getent group** para obtener la información de grupo y el
comando **cut** para extraer los nombres de los usuarios y si el grupo no existe, se informa al
usuario.

`mostrar_usuarios_grupo() {`
    `read -p "Ingrese el nombre del grupo: " grupo`
    `if getent group "$grupo" &>/dev/null; then`
        `echo "Usuarios en el grupo $grupo:"`
        `getent group "$grupo" | cut -d: -f4`
    `else`
        `echo "Error: El grupo '$grupo' no existe."`
    `fi`
`}`

* **Mostrar todo la información disponible respecto a un usuario:** Para mostrar la
información del usuario, utilizamos comandos como: **id -nG** que nos muestra los grupos a los
que pertenece, **who** para ver la terminal que se está utilizando actualmente, **ls -ld** para ver
los permisos de mi directorio personal y **passwd -S** para ver el estado de mi contraseña. De
lo contrario si el usuario no existe, nos mostrara un mensaje de error.

`mostrar_información_usuario() {`
    `read -p "Ingrese el nombre del usuario: " usuario`
    `if id "$usuario" &>/dev/null; then`
        `echo "Información del usuario $usuario:"`
        `echo "Grupos: $(id -nG "$usuario")"`
        `echo "Terminal: $(who | grep "$usuario" | awk '{print $2}' | uniq || echo "No hay terminal activa")"`
        `echo "Permisos de inicio: $(ls -l /home/$usuario 2>/dev/null | grep -e "^d" -e "^-" || echo "Sin información disponible")"`
        `echo "Contraseña configurada: $(sudo passwd -S "$usuario" | awk '{print $2}')"`
    `else`
        `echo "Error: El usuario '$usuario' no existe."`
    `fi`
`}`

* **Función para mostrar el menú y mostrar las opciones seleccionadas:** Muestra el
menú creado con toda la información de los usuarios, grupos, entre otros. Dependiendo de
la opción o el número seleccionado se ejecuta la función determinada, si la opción no es la
correcta, le pedirá que se repita de nuevo.

` while true; do

    echo "\nMenú Principal:"
    echo "1. Listar los usuarios existentes en el sistema"
    echo "2. Listar todos los grupos existen en el sistema"
    echo "3. Listar las terminales disponibles en el sistema"
    echo "4. Mostrar a qué grupos pertenece un usuario"
    echo "5. Mostrar los usuarios de un grupo"
    echo "6. Mostrar toda la información disponible respecto a un usuario"
    echo "7. Salir"
    read -p "Seleccione una opción: " opción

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
            mostrar_información_usuario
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


**Subir archivo logs**
* Para subir un archivo **.csv** desde el CMD de Windows utilizando **scp**, emplearemos el siguiente comando. Este comando permitirá transferir el archivo a través del **servidor SSH** y cargarlo en el directorio seleccionado, en este caso, en la carpeta "Documentos".

`scp -P 2226 C:\Users\Francisco\Downloads\logs_01SO01-Oct24–Mar25_20241221-0944.csv sarmientoSSH@192.168.1.108:/home/sarmientoSSH/Documentos`



**Realizar un filtrado con AWK**

* Con el siguiente comando, podemos filtrar los datos requeridos, en este caso: "Nombre completo del usuario", "Nombre del evento" y "Dirección IP" desde donde se realizaron las acciones. En este comando podemos identificar los siguientes aspectos: **-F ','**, que nos ayuda a delimitar los campos con una coma; **{print $2, $6, $9}**, que imprime los campos que necesitamos: la columna 2 para el "Nombre completo del usuario", la columna 6 para el "Nombre del evento" y la columna 9 para la "Dirección IP"; **sort**, que ordena las líneas para preparar la entrada para el siguiente paso; y **uniq**, que elimina las líneas duplicadas.

`awk -F ',' '{print $2, $6, $9}' logs_01SO01-Oct24–Mar25_20241221-0944.csv | sort | uniq`

**Seleccione nombre completo de usuario**

* Con la siguiente serie de comandos, creamos un script interactivo que muestra un menú con los nombres completos de los usuarios. Al seleccionar un número correspondiente a un usuario, el script muestra las opciones de "Nombre del evento" y "Marca de tiempo" (hora y fecha) asociadas a ese usuario. Este proceso se realiza utilizando comandos como **awk** para extraer los datos, **sort** para ordenar los usuarios, y **uniq** para eliminar duplicados, además de utilizar sed para seleccionar el usuario elegido y mostrar los eventos relacionados con la marca de tiempo.

 `#!/bin/bash`

1. Definir el archivo CSV
`archivo="logs_01SO01-Oct24–Mar25_20241221-0944.csv"`

2. Mostrar un menú con los usuarios únicos
`echo "Selecciona un nombre completo de usuario:"
awk -F ',' '{print $2}' "$archivo" | sort | uniq | nl`

3. Leer la selección del usuario
`read -p "Ingresa el número del usuario: " seleccion`

4. Obtener el nombre completo de usuario basado en la selección
`usuario=$(awk -F ',' '{print $2}' "$archivo" | sort | uniq | sed -n "${seleccion}p")`

5. Mostrar los "Nombre de evento" y la marca de tiempo para el usuario seleccionado
`echo -e "\nEventos para el usuario $usuario:"`

`awk -F ',' -v usuario="$usuario" '$2 == usuario {print $1, $6}' "$archivo"`


**Generar un archivo de salida separado por ¨;¨ con el nombre de archivo ¨usuario-fechaActual.csv¨**

* El script obtiene la fecha actual en formato DD_MM_YYYY con fecha_actual=$(date +"%d_%m_%Y"), y luego crea el nombre del archivo de salida reemplazando los espacios en el nombre del usuario por guiones bajos y añadiendo la fecha con archivo_salida="${usuario// /_}-${fecha_actual}.csv". Luego, utiliza awk para filtrar las filas correspondientes al usuario seleccionado y guarda los resultados en el archivo en formato CSV separado por ;, mostrando la marca de tiempo y el nombre del evento. Finalmente, el script confirma que el archivo se ha generado correctamente. Por ejemplo, si seleccionas al usuario "JORGE FRANCISCO SARMIENTO MOLINA" y la fecha es 11_01_2025, el archivo generado será JORGE_FRANCISCO_SARMIENTO_MOLINA-11_01_2025.csv, conteniendo las columnas "Marca de tiempo" y "Nombre de evento" separadas por ;.

`#!/bin/bash`

1. Definir el archivo CSV de entrada
`archivo="logs_01SO01-Oct24–Mar25_20241221-0944.csv"`

2. Obtener la fecha actual en formato DD_MM_YYYY
`fecha_actual=$(date +"%d_%m_%Y")`

3. Mostrar un menú con los usuarios únicos
`echo "Selecciona un nombre completo de usuario:"
awk -F ',' '{print $2}' "$archivo" | sort | uniq | nl`

4. Leer la selección del usuario
`read -p "Ingresa el número del usuario: " seleccion`

5. Obtener el nombre completo de usuario basado en la selección
`usuario=$(awk -F ',' '{print $2}' "$archivo" | sort | uniq | sed -n "${seleccion}p")`

6. Crear el nombre del archivo de salida con el formato solicitado
`archivo_salida="${usuario// /_}-${fecha_actual}.csv"`

7. Mostrar los "Nombre de evento" y la marca de tiempo para el usuario seleccionado
`echo "Generando el archivo: $archivo_salida"`

8. Extraer los eventos y marca de tiempo, y guardarlos en el archivo de salida, separado por ";"
`awk -F ',' -v usuario="$usuario" '$2 == usuario {print $1 ";" $6}' "$archivo" > "$archivo_salida"`

9. Confirmar que el archivo ha sido creado
`echo "El archivo se ha generado exitosamente como $archivo_salida"`


**Enviar el archivo fuera del servidor y abrir en Windows**

* Para transferir un archivo desde el servidor CentOS a un cliente Windows, primero descargamos e instalamos la aplicación WinSCP en el cliente Windows. Después de completar la instalación, abrimos WinSCP y configuramos la conexión al servidor CentOS. Ingresamos la dirección IP del servidor el cual seria "192.168.1.108", el puerto en el que se encuentra el servidor el cual seria "2226", el nombre de usuario de acceso al servidor en este caso, "sarmientoSSH", y la contraseña correspondiente. Al establecer la conexión, se nos presentará una interfaz con el escritorio del servidor y el cliente, donde podremos navegar por los directorios del servidor CentOS y del cliente Windows.

En el panel del servidor, buscamos el directorio donde se encuentra el archivo JORGE_FRANCISCO_SARMIENTO_MOLINA-11_01_2025.csv que queremos transferir y lo seleccionamos. En el panel del cliente Windows, seleccionamos el directorio de destino donde deseamos guardar el archivo. Luego, arrastramos y soltamos el archivo desde el servidor CentOS al directorio de Windows. Una vez completada la transferencia, abrimos el archivo en Windows para asegurarnos de que se haya transferido correctamente y que contenga la información esperada, como los datos generados por el script. Esto confirma que la transferencia del archivo fue exitosa y que la integridad de los datos se mantiene.

# Conclusión 
En conclusión, esta práctica nos mostró cómo la automatización puede hacer más eficientes las tareas cotidianas en la administración de sistemas. A través del desarrollo de un script en Bash y el uso de herramientas como scp, WinSCP y AWK, aprendimos a gestionar usuarios, grupos y transferir archivos entre servidores de manera más ágil. Este ejercicio no solo simplificó procesos, sino que también nos dio una comprensión más profunda de cómo trabajar con servidores y archivos en diferentes plataformas.

# Recomendaciones 
* Cree este tipo de scripts para obtener información más detallada sobre usuarios o grupos, lo
cual facilita la administración del sistema.
* Explicar el uso de cada herramienta, sería útil describir de manera sencilla qué hace cada herramienta, como el menú de scripts, AWK y WinSCP.
* Incluir ejemplos concretos sobre cómo usar AWK para filtrar datos o cómo funciona el menú de scripts, hará que sea más fácil comprender cómo se aplican estas herramientas en situaciones reales.

# Referencias 
[1] Trescomatres, Crear menú en Bash Script, sep. de 2024. dirección: https://blog.trescomatres.
com/2022/08/crear-menu-en-bash-script/. 

[2] G. B y G. B, «Cómo usar el comando SCP para transferir archivos», Tutoriales Hostinger, 15 de mayo de 2024. https://www.hostinger.es/tutoriales/comando-scp