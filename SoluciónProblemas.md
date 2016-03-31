# Solución de problemas #

Durante el uso del sistema se le puede presentar algún problema, bien relacionado con la pantalla, redes, el rendimiento del equipo, sonido u otros. A continuación se describen posibles **soluciones a los problemas** más frecuentes y unas nociones sobre comandos y herramientas de diagnóstico que le serán útiles en estas tareas.

# <a name="Problemas de pantalla" />Problemas de pantalla #

Los **problemas de pantalla** pueden estar relacionados con los drivers, la resolución y la aceleración.

# Drivers  #

Lo más importante y lo que soluciona la mayor parte de los problemas gráficos es instalar el **driver** apropiado para su tarjeta gráfica. Si el sistema no lo ha encontrado e instalado automáticamente, aún puede utilizar **Jockey**, un instalador de controladores adicionales.

Desde el menú «Preferencias» puede acceder a «Controladores adicionales». Tras una búsqueda automática, el programa le indicará si ha encontrado drivers que puedan servirle a su sistema.

<img src="/gecos-team/gecos-doc/wiki/images/problemas-jockey1.png" width="280" alt=" "> <img src="/gecos-team/gecos-doc/wiki/images/problemas-jockey2.png" width="280" alt=" ">
  
Paso 1: Abra «Controladores adicionales»\\ en el menú «Preferencias».

Paso 2: Si hay alguno disponible\\ escoja el adecuado para su tarjeta. 

Si esto tampoco arregla el problema, lo más conveniente es conocer el modelo exacto de su tarjeta gráfica, para ello puede usar el comando <code>lspci</code>. Entre los dispositivos que aparecen listados, mire las entradas que comienzan por «VGA». Con esto podrá buscar una solución específica para su tarjeta.

# Aceleración #

Para saber si la **aceleración** gráfica está activada, utilice el comando <code>glxinfo</code> (si no está instalado, haga <code>sudo apt-get install mesa-utils</code>). Escriba <code>glxinfo | grep rendering</code> para mostrar la parte relevante, si aparece <code>direct rendering: Yes</code> significa que está activada la aceleración.

<img src="/gecos-team/gecos-doc/wiki/images/:problemas-glxinfo.png" width="300" alt="">

Tras instalar <code>mesa-utils</code>, al ejecutar el\\ comando <code>glxinfo</code> indicará si hay aceleración.

Si no está activada, puede haber un problema con los drivers de la tarjeta gráfica.

# Resolución #

Puede modificar la **resolución** de pantalla y la tasa de refresco desde el menú «Preferencias» en «Ajustes de monitor».

<img src="/gecos-team/gecos-doc/wiki/images/problemas-monitor1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-monitor2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-xrandr.png" width="280" alt=" ">

Paso 1: Vaya a «Ajustes de monitor» en el menú «Preferencias».

Paso 2: Elija la resolución y la tasa de refresco en el desplegable.

Otra opción es usar el comando <code>xrandr</code>.

También es posible hacerlo con el comando <code>xrandr</code> desde la consola. Para ello debe indicar el monitor afectado y la nueva resolución, por ejemplo: <code><nowiki>xrandr --output default --mode 1024x768</nowiki></code>.
# <a name="Problemas de red" />Problemas de red #

Entre los **problemas de red** más comunes está el que no funcione la conexión ethernet o wifi, que puede estar causado porque el sistema no haya reconocido la tarjeta o que no esté bien configurada. También a veces aún existiendo una conexión establecida, pueden no funcionar las páginas web, el correo, etc. A continuación se explican algunas nociones para diagnóstico de red y configuración de redes.

# Drivers #

Para conocer el modelo de su tarjeta de red o wifi, puede usar el comando <code>lspci</code>. Mostrará todos los dispositivos conectados a ese bus, mire las entradas que comienzan por «Network» y «Ethernet».

A veces no existe **driver** en Linux para ciertas tarjetas inalámbricas. En estos casos se puede intentar instalar el driver <code>.inf</code> con la opción «Controladores para redes inalámbricas de Windows» del menú «Preferencias».

<img src="/gecos-team/gecos-doc/wiki/images/problemas-ndis1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-ndis2.png" width="280" alt=" ">

Paso 1: Presione «Instalar controlador nuevo».

Paso 2: Escoja el fichero <code>.inf</code> e instálelo.

Con este procedimiento la tarjeta ya debería ser reconocida por el sistema.
# Comando ifconfig #

El **comando <code>ifconfig</code>** muestra las interfaces de red disponibles. Las de tipo ethernet (cableadas) tienen el prefijo <code>eth</code> y las wifi (inalámbricas) el prefijo <code>wlan</code>. Para que una interfaz de red tenga conexión, debe tener asignada una dirección IP. Si el comando ifconfig no muestra dirección IP alguna, deberá configurarlo.

Si en su red esto debe hacerse a mano, vaya a «Preferencias» y «Conexiones de red». En la pestaña «Ajustes de IPv4» podrá escoger el método «Manual» y rellenar los campos «Dirección IP» y «Servidores de DNS».

Si en su red se asignan las direcciones IP de manera automática, escoja «Automático (DHCP)».

<img src="/gecos-team/gecos-doc/wiki/images/problemas-red1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-red2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-red3.png" width="280" alt=" ">

Conexiones de red.

Conexión configurada en modo manual. Debe rellenar la dirección IP y los DNS.

Modo automático por DHCP, no requiere introducir dirección IP o DNS.  |

Una vez hecho esto con los datos correctos, su equipo debería tener conexión.

# Comando ping #

El **comando <code>ping</code>** sirve para comprobar si un equipo de la red local o de Internet responde. Si el destinatario es un //host// que se presupone que está siempre disponible, puede servir para comprobar si la conexión funciona, por ejemplo: <code>ping www.wikipedia.org</code>

Deberían ir apareciendo líneas indicando los milisegundos que tarda en llegar la señal. Basta dejar funcionando el comando unos segundos para ver este proceso y terminarlo con la combinación de teclas <code>Ctrl-C</code>. El resumen final debería indicar que se han perdido el 0% de los paquetes (0% packet loss) o un porcentaje muy bajo, ya que si es medio o alto significará que la conexión no es estable.

# <a name="Problemas de rendimiento" />Problemas de rendimiento #

Los **problemas de rendimiento** pueden estar relacionados con algún proceso que esté consumiendo demasiados ciclos de CPU, memoria o que se haya quedado bloqueado. Puede bajarle la prioridad para que no afecte a los demás procesos o también detenerlo, finalizarlo o matarlo.

Estas operaciones las puede realizar con la interfaz gráfica del «Administrador de tareas» o «Monitor del sistema». También es posible mediante consola, con el comando <code>kill</code> o <code>top</code>.

# Administrador de tareas o Monitor del sistema #

Con el **Administrador de tareas o Monitor del sistema** puede controlar los procesos del sistema de forma gráfica.

<img src="/gecos-team/gecos-doc/wiki/images/problemas-rendimiento1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-rendimiento2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-rendimiento3.png" width="280" alt=" ">

Paso 1: En el menú de aplicaciones, en «Herramientas del sistema», se encuentra el «Administrador de tareas».

Paso 2: Mostrará información sobre las aplicaciones (procesos) abiertos ahora mismo. Haciendo clic derecho puede detener, continuar, finalizar, matar y cambiar la prioridad. 

Paso 3: Los niveles de prioridad son -10 (la más alta), -5, 0, 5 y 10 (la más baja).

<img src="/gecos-team/gecos-doc/wiki/images/:cinnamon-monitordelsistema2.png" width="300" alt="Monitor del sistema">

A continuación se explica qué significa cada opción:

  * **Detener:** para la ejecución del proceso (reanúdelo con la opción «Continuar»).
  * **Continuar:** reanuda la ejecución de un proceso detenido con anterioridad.
  * **Finalizar:** intenta cerrar el proceso de forma ordenada y liberando recursos.
  * **Matar:** cierra el proceso de manera inmediata.
  * **Cambiar la prioridad:** modifica la prioridad de ejecución del proceso, hay varios niveles: -10 (la más alta), -5, 0, 5 y 10 (la más baja).

En el caso del «Monitor del sistema» las opciones son iguales.
# Comando kill #

El **comando <code>kill</code>** sirve para enviar señales a procesos, entre ellas la señal de terminación o salida. Las formas más frecuentes de utilizar este comando son las siguientes (suponiendo que el ID del proceso es 1234):

  * <code>kill 1234</code>: manda la señal de terminación al proceso, y éste la captura pudiendo obedecer o no. Permite que el proceso libere recursos y termine de forma ordenada.
  * <code>kill -9 1234</code>: manda la señal de terminación inmediata al proceso, que no puede ser ignorada.

El ID del proceso puede averiguarlo con el comando <code>top</code> o con <code>ps ax | grep nombredeprograma</code>. Con la orden <code>killall nombredeprograma</code> o <code>killall -9 nombredeprograma</code> no necesitará el ID.
# Comando top #

<img src="/gecos-team/gecos-doc/wiki/images/cinnamon-top.png" width="300" alt="">

El **comando <code>top</code>** muestra los procesos en ejecución, su consumo de procesador y memoria, el usuario que lo lanzó, su ID y otros datos de interés.

Una vez dentro de <code>top</code> si presiona las siguientes teclas podrá realizar algunas funciones:

  * <code>Tecla u</code>: filtrar por usuario, solo los procesos que haya lanzado el usuario que escriba saldrán en pantalla.
  * <code>Tecla k</code>: termina el proceso con el ID que se le indique.
# Cambiar de tty #

Si el sistema se ha vuelto inestable y el escritorio gráfico no responde, puede intentar cambiar a modo consola abriendo una <code>tty</code>. Esto se hace con la combinación de teclas <code>Ctrl-Alt-F1</code> (desde F1 hasta F6) y podrá introducir comandos para cerrar los procesos que estén provocando los problemas. Si en algún momento quiere volver al escritorio gráfico, use <code>Ctrl-Alt-F7</code>.

# <a name="Problemas de sonido" />Problemas de sonido #

No suelen producirse muchos **problemas de sonido**, ya que la mayoría de las tarjetas de sonido son configuradas automáticamente durante la instalación. Si no es así, puede conocer el modelo exacto de su tarjeta con el comando <code>lspci</code>, en las entradas que comienzan por «Audio». Con esto podrá buscar una solución específica para su tarjeta.

Si el volumen es demasiado bajo o alto, o está descompensado el estéreo, puede configurarlo sencillamente. También si dispone de varias tarjetas de sonido, puede escoger en cada momento cuál usar.

# Volumen y estéreo #

En el panel inferior dispone de un control de **volumen** con el que puede subir o bajar el volumen y también silenciarlo completamente. En «Configuración del sonido» puede acceder a más opciones, como el balance del **estéreo**.

<img src="/gecos-team/gecos-doc/wiki/images/problemas-sonido1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-sonido2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/problemas-sonido3.png" width="280" alt=" ">

Control de volumen al 100%. En «Configuración del sonido» hay más opciones.
Puede balancear la salida de sonido para ajustar el estéreo.
Aquí puede comprobar las distintas salidas a izquierda y derecha.

# Selección de tarjeta #

Si dispone de **varias tarjetas** de sonido, por ejemplo una interna o integrada y una externa USB, puede seleccionar cuál usar en cada momento desde la opción «Dispositivo de salida» del menú de sonido.

<img src="/gecos-team/gecos-doc/wiki/images/problemas-sonido4.png" width="280" alt="">

Selección del «Dispositivo de salida». En\\ este caso sólo hay una opción disponible.


# <a name="Comandos para diagnóstico"/>Comandos para diagnóstico #

Entre los **comandos para diagnóstico** que le pueden resultar útiles a la hora de resolver problemas, se encuentran los siguientes:

|  Comando  |  Llamada  |  Resultado  |
| ------ | ------ | ------ |
|  **addgroup**  | <code>addgroup migrupo</code> | Crea el grupo de usuarios <code>migrupo</code>. |
|  **adduser**  | <code>adduser juan</code> | Crea el usuario <code>juan</code> con la contraseña y los datos que indique al asistente. Para borrar un usuario utilice el comando <code>deluser</code>. |
|  **apt-add-repository**  | <code>apt-add-repository 'deb http://myserver/path/to/repo stable myrepo' </code> | Añade el repositorio adicional indicado en la URL. Vea más información en «[Instalación de aplicaciones](https://github.com/gecos-team/gecos-doc/wiki/Instalacion_Aplicaciones)». |
|  **apt-cache**  | <code>apt-cache search 7z</code> | Busca todos los paquetes de software disponibles para ser instalados que tengan relación con el término indicado, en este caso el formato de compresión <code>7z</code>. |
|  **apt-get**  | <code>apt-get install nombredepaquete</code> | Instala el paquete indicado a partir del repositorio, donde hay un amplio catálogo de software. Puede utilizar la tecla tabulador para autocompletar el nombre del paquete si no lo recuerda. Vea más información en «[Instalación de aplicaciones](https://github.com/gecos-team/gecos-doc/wiki/Instalacion_Aplicaciones)». |
|  :::  | <code>apt-get remove nombredepaquete</code> | Elimina el paquete indicado. Puede utilizar la tecla tabulador para autocompletar el nombre del paquete si no lo recuerda. |
|  :::  | <code>apt-get autoremove</code> | Elimina las dependencias que ya no sean necesarias y que hayan quedado en el sistema tras las desinstalaciones anteriores. |
|  :::  | <code>apt-get update</code> | Actualiza la lista de paquetes disponibles. Se recomienda hacerlo antes de buscar o instalar paquetes, para que el índice esté al día. |
|  **cat**  | <code>cat mitexto.txt</code> | Muestra el contenido del fichero <code>mitexto.txt</code>. |
|  :::  | <code>cat -n mitexto.txt</code> | Muestra el contenido del fichero y numera las líneas. |
|  **cd**  | <code>cd directorio1</code> | Se mueve al directorio indicado. Para conocer en qué directorio se encuentra en cada momento, utilice el comando <code>pwd</code>. |
|  :::  | <code>cd ..</code> | Se mueve al directorio superior al actual. |
|  **cp**  | <code>cp origen.txt destino.txt</code> | Copia el fichero <code>origen.txt</code> en <code>destino.txt</code>. Para mover ficheros utilice el comando <code>mv</code>. |
|  :::  | <code>cp -R directorio1 directorio2</code> | Copia el <code>directorio1</code> recursivamente (todo su contenido) en <code>directorio2</code>. |
|  **crontab**  | <code>crontab</code> | Permite programar la ejecución de tareas (por ejemplo scripts) a ciertas horas y días. |
|  :::  | <code>crontab -l</code> | Muestra las tareas programadas. |
|  :::  | <code>crontab -e</code> | Edita las tareas programadas. Su edición es como la de un fichero de texto. |
|  **date**  | <code>date</code> | Muestra la fecha y hora del sistema. |
|  **deluser**  | <code>deluser usuario</code> | Elimina a <code>usuario</code>. Se puede incluir la opción <code>--remove-home</code> para eliminar su directorio home. Para crear un usuario utilice el comando <code>adduser</code>. |
|  **df**  | <code>df</code> | Muestra el espacio en uso de los distintos sistemas de almacenamiento. |
|  :::  | <code>df -h</code> | Las cantidades aparecen en formato legible por humanos (K, M, G). |
|  **du**  | <code>du</code> | Muestra cuánto ocupa cada fichero y directorio de la ruta actual. |
|  :::  | <code>du -h</code> | Las cantidades aparecen en formato legible por humanos (K, M, G). |
|  **file**  | <code>file mifichero</code> | Determina el formato del fichero indicado. |
|  **free**  | <code>free</code> | Indica la cantidad de memoria en uso y libre. |
|  :::  | <code>free -m</code> | Muestra la cantidad en megabytes. Otras posibilidades son bytes <code>-b</code>, kilobytes <code>-k</code> y gigabytes <code>-g</code>. |
|  **gdebi**  | <code>gdebi nombredelpaquete.deb</code> | Instala el paquete <code>.deb</code> indicado. Vea más información en «[Instalación de aplicaciones](https://github.com/gecos-team/gecos-doc/wiki/Instalacion_Aplicaciones)». |
|  **gnome-screenshot**  | <code>gnome-screenshot -i</code> | Captura la pantalla con diversas opciones (completa, ventana, zona seleccionada) que se pueden elegir gráficamente. |
|  **grep **  | <code>grep patrón milog.log</code> | Muestra las líneas coincidentes del fichero <code>milog.log</code> con el patrón que se le pase. El patrón puede ser texto plano o una expresión regular. |
|  **groups**  | <code>groups juan</code> | Muestra los grupos a los que pertenece el usuario <code>juan</code>. |
|  **gunzip**  | <code>gunzip comprimido.gz</code> | Descomprime el fichero <code>comprimido.gz</code>. Para comprimir utilice el comando <code>gzip</code>. |
|  **gzip**  | <code>gzip fichero</code> | Comprime un fichero. Para comprimir un directorio, use el comando <code>tar</code>. Para descomprimir utilice el comando <code>gunzip</code>. |
|  **head**  | <code>head milog.log</code> | Muestra las primeras 10 líneas del fichero <code>milog.log</code>. Si quiere un número diferente de líneas, debe usar la opción <code>-n</code> indicando a continuación el número de líneas. |
|  **ifconfig**  | <code>ifconfig</code> | Muestra información sobre las interfaces de red presentes. Con la opción <code>-a</code> se indican incluso las que estén desactivadas. |
|  **kill**  | <code>kill 1234</code> | Manda la señal de salida (exit) al proceso de ID 1234. |
|  :::  | <code>kill -9 1234</code> | Termina el proceso de ID 1234 directamente. |
|  **killall**  | <code>killall firefox</code> | Manda la señal de salida (exit) a la aplicación <code>firefox</code>. |
|  :::  | <code>killall -9 firefox</code> | Termina la aplicación directamente. |
|  **last**  | <code>last</code> | Muestra los últimos usuarios que se han logueado en el sistema. |
|  **ls**  | <code>ls</code> | Muesta el contenido del directorio actual. |
|  :::  | <code>ls -alh</code> | Muestra el contenido del directorio actual, incluyendo ficheros ocultos (<code>-a</code>), en formato lista (<code>-l</code>) y con el tamaño de cada elemento en cantidades legibles por humanos (<code>-h</code>). |
|  **lspci**  | <code>lspci</code> | Lista todos los dispositivos PCI. |
|  **lsusb**  | <code>lsusb</code> | Lista todos los dispositivos USB. |
|  **man**  | <code>man</code> | Muestra la ayuda de cualquier comando. |
|  :::  | <code>man ls</code> | Muestra la ayuda del comando <code>ls</code>. |
|  **md5sum**  | <code>md5sum imagen.iso</code> | Calcula el //hash// MD5 del fichero <code>imagen.iso</code>. | 
|  :::  | <code>md5sum -c md5sums.txt</code> | Compara los //hashes// MD5 de los ficheros indicados en <code>md5sums.txt</code> con los de los ficheros del directorio. |
|  **mv**  | <code>mv origen.txt destino.txt</code> | Mueve el fichero <code>origen.txt</code> a <code>destino.txt</code>. El efecto es que queda renombrado. Para copiar ficheros utilice el comando <code>cp</code>. |
|  **nano**  | <code>nano mitexto.txt</code> | Permite el editar el fichero <code>mitexto.txt</code>. Una vez dentro puede desplazarse a través del texto con las teclas del cursor. Las acciones más frecuentes aparecen descritas en la parte inferior de la pantalla, siendo <code>|</code> la tecla <code>Ctrl</code>. De modo que puede guardar los cambios con <code>|O</code>, buscar una cadena dentro del texto con <code>|W</code> y salir con <code>|X</code>. La ayuda se muestra con <code>|G</code>. |
|  **netstat**  | <code>netstat</code> | Muestra conexiones de red, interfaces <code>-i</code>, estadísticas de red <code>-s</code>, tablas de enrutamiento <code>-r</code> y más. |
|  **ntpdate**  | <code>sudo ntpdate -s pool.ntp.org</code> | Sincroniza la hora con la del servidor NTP. |
|  **passwd**  | <code>passwd usuario</code> | Modifica la contraseña de <code>usuario</code>. |
|  **ping**  | <code>ping www.google.es</code> | Hace ping a la dirección indicada hasta que presione <code>Ctrl C</code>. Es útil para saber si tiene acceso a Internet durante sus pruebas de red. |
|  **ps**  | <code>ps</code> | Muestra el árbol de procesos. |
|  **pwd**  | <code>pwd</code> | Muestra el directorio en el que se encuentre actualmente. |
|  **python-dialog**  | <code>python-dialog</code> | Crea interfaces gráficas sencillas para aplicaciones de modo consola. Consulte su [documentación](https://pypi.python.org/pypi/pythondialog) para más detalles. |
|  **reboot**  | <code>reboot</code> | Reinicia el sistema. |
|  **rm**  | <code>rm mifichero.txt</code> | Elimina el fichero <code>mifichero.txt</code>. Para eliminar directorios y su contenido debe usar la opción recursiva <code>-R</code>. Tenga cuidado con este comando ya que lo que sea borrado no podrá recuperarse. |
|  **scrot**  | <code>scrot -d 5 captura.png</code> | Captura la pantalla cuando pasen 5 segundos. Con la opción <code>-c</code> muestra una cuenta atrás. |
|  **shutdown**  | <code>shutdown -h now</code> | Apaga el equipo de forma segura. |
|  **sort**  | <code>sort milista.txt</code> | Ordena las líneas de un fichero de texto o la salida de otro comando. El orden por defecto es el alfabético pero hay más opciones, por ejemplo con <code>-r</code> se invierte. |
|  **ssh**  | <code>ssh usuario@maquinaremota</code> | Se conecta a la máquina remota con el nombre de usuario indicado. Una vez dentro, puede ejecutar comandos como si de la consola local se tratase. Para salir, escriba <code>exit</code>. |
|  **tail**  | <code>tail milog.log</code> | Muestra las últimas 10 líneas del fichero <code>milog.log</code>. Si quiere un número diferente de líneas, debe usar la opción <code>-n</code>. |
|  **tar**  | <code>tar</code> | Empaqueta y desempaqueta ficheros, con la posibilidad de compresión y descompresión. |
|  :::  | <code>tar -czvf img.tar.gz Imágenes/</code> | Empaqueta el directorio <code>Imágenes/</code> en <code>img.tar.gz</code> con compresión gzip. |
|  :::  | <code>tar -xvf img.tar.gz</code> | Desempaqueta y descomprime <code>img.tar.gz</code>. |
|  **time**  | <code>time</code> | Ejecuta y calcula el tiempo que tarda el comando que le pase como parámetro. |
|  **top**  | <code>top</code> | Muestra los procesos en ejecución. Una vez dentro puede filtrar por usuario. presionando la tecla <code>u</code> y ocultar los procesos ociosos o zombies con la tecla <code>i</code>. |
|  **unzip**  | <code>unzip mizip.zip</code> | Descomprime el fichero <code>mizip.zip</code>. Para comprimir utilice el comando <code>zip</code>. |
|  **usermod**  | <code>usermod</code> | Modifica una cuenta de usuario. |
|  :::  | <code>usermod -c "Nuevo nombre" -G grupo1 grupo2 usuario</code> | Modifica el nombre y los grupos a los que pertenece <code>usuario</code>. |
|  **vim**  | <code>vim mitexto.txt</code> | Permite editar el fichero <code>mitexto.txt</code>. Una vez dentro puede desplazarse a través del texto con las teclas del cursor. Cuando vaya a comenzar a editar por primera vez o después de ejecutar un comando, debe pulsar la tecla <code>Insertar</code>. Para ejecutar un comando debe presionar antes <code>Escape</code> para salir del modo escritura y luego, para guardar los cambios teclear <code>:w</code>, para guardar y salir <code>:x</code>, para salir sin haber hecho cambios <code>:q</code> y para salir descartando los cambios <code>:q!</code>. Con <code>:h</code> aparece la ayuda. |
|  **wget**  | <code>wget</code> | Descarga un recurso que se encuentre en una URL. |
|  :::  | <code>wget -c http://.../linux.iso</code> | Permite reanudar la descarga si se cortó anteriormente. Muy útil para ficheros grandes. |
|  **who**  | <code>who</code> | Muestra quien está logueado en el sistema. |
|  :::  | <code>who -b</code> | Muestra la fecha y hora del arranque del sistema. |
|  **zenity**  | <code>zenity</code> | Crea diálogos sencillos para interactuar de forma gráfica con el usuario. Existen multitud de posibilidades, como calendario, formularios, selección de archivos, contraseña, progreso y más. Consulte su [documentación](https://help.gnome.org/users/zenity/stable/index.html.es|) para más detalles. |
|  **zip**  | <code>zip mizip.zip fichero1 fichero2</code> | Comprime en formato zip los ficheros que se le indiquen. Para descomprimir utilice <code>unzip</code>. |
|  :::  | <code>zip mizip.zip -r directorio1</code> | Comprime un directorio recursivamente. |

Si necesita ayuda adicional sobre estos comandos, use <code>man</code> para acceder al manual. Por ejemplo, para mostrar la ayuda del comando <code>usermod</code> escriba <code>man usermod</code>.

Es posible que para ejecutar algunos comandos necesite privilegios de superusuario. Para ello, anteponga la orden <code>sudo</code> e introduzca su contraseña.
# Otros #

Si necesita ayuda para la **solución de otros problemas**, puede utilizar los [foros](http://www.guadalinex.org/participa/foros).