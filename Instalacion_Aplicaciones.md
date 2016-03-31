# Instalación de aplicaciones #

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Si desea hacerlo de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando <code>apt-get</code> o </code>gdebi</code>. Necesitará privilegios de administrador (comando </code>sudo</code>) para llevar estas operaciones a cabo.

# Instalación con apt-get #
<WRAP right round info 40%>
Para instalar aplicaciones de forma visual utilice gdebi-gtk, Centro de software de Lubuntu o Synaptic, explicados a continuación.
</WRAP>

Si prefiere utilizar la consola, puede **instalar aplicaciones con <code>apt-get</code>** tecleando las órdenes. Los comandos básicos son:

  * **Instalar:** <code>sudo apt-get install paquete</code>
  * **Desinstalar:** <code>sudo apt-get remove paquete</code>

Puede utilizar la tecla tabulador para autocompletar el nombre del paquete en caso de que no se acuerde o quiera ver las opciones disponibles.

En el ejemplo instalaremos el paquete <code>p7zip</code> para trabajar con ficheros comprimidos con el formato <code>.7z</code>.

<img src="/gecos-team/gecos-doc/wiki/images/aptget1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/aptget2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/aptget3.png" width="280" alt=" ">

Paso 1: Abra una terminal y escriba el comando <code>sudo apt-get install p7zip</code>. Esto lanzará la instalación.  

Paso 2: Confirme que quiere instalarlo presionando <code>S</code> y el proceso finalizará después de unos segundos.  

Paso 3: Para comprobar que se ha instalado correctamente, escriba el comando <code>p7zip -h</code> que muestra la ayuda. 

Para continuar con el mismo ejemplo, ahora probaremos a desinstalar el mismo programa que acabamos de instalar.

<img src="/gecos-team/gecos-doc/wiki/images/aptget4.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/aptget5.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/aptget6.png" width="280" alt=" ">

Paso 1: Abra una terminal y escriba el comando <code>sudo apt-get remove p7zip</code>. Esto lanzará la desinstalación.  

Paso 2: Confirme que quiere desinstalarlo presionando <code>S</code> y el proceso finalizará después de unos segundos.  

Paso 3: Ahora si intenta ejecutar el comando <code>p7zip -h</code> podrá ver que el sistema no lo encuentra. 

El comando <code>apt-get</code> se encarga de resolver las dependencias a la hora de instalar cualquier paquete. Cuando desinstale un paquete, puede eliminar las dependencias que ya no sean necesarias automáticamente con <code>sudo apt-get autoremove</code>.

**Otras opciones** que pueden resultarle de utilidad son las siguientes:
  * **<code>apt-cache search</code>**: Busca todas las aplicaciones relacionadas con la palabra indicada. Por ejemplo: <code>apt-cache search 7z</code>. En la primera columna se muestra el nombre del paquete, utilícelo a la hora de instalarlo con <code>sudo apt-get install nombredepaquete</code>.
  * **<code>sudo apt-get update</code>**: Actualiza la lista de paquetes disponibles. Se recomienda hacerlo antes de buscar o instalar paquetes, para que el índice esté al día.
  * **<code>apt-get help</code>**: Muestra la ayuda del comando con todas sus opciones.

Puede **añadir repositorios** de software adicionales con el comando **apt-add-repository** que se encuentra en el paquete <code>python-software-properties</code>. Las formas de añadir repositorios son:
  * <code>apt-add-repository 'deb http://myserver/path/to/repo stable myrepo' </code>
  * <code>apt-add-repository 'http://myserver/path/to/repo myrepo' </code>
  * <code>apt-add-repository 'https://packages.medibuntu.org free non-free' </code>
  * <code>apt-add-repository http://extras.ubuntu.com/ubuntu</code>
  * <code>apt-add-repository ppa:user/repository</code>

Tras incorporar nuevos repositorios, actualice el índice con <code>sudo apt-get update</code>.
# Instalación con gdebi #

A veces algunas aplicaciones se distribuyen en paquetes <code>.deb</code> que pueden ser instalados con **gdebi**. La **instalación con gdebi** puede realizarse a través de la consola o con su interfaz gráfica llamada **gdebi-gtk**.

Estos son los pasos para la instalación con gdebi.

<img src="/gecos-team/gecos-doc/wiki/images/gdebi1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gdebi2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gdebi3.png" width="280" alt=" ">

Paso 1: Lance la instalación con <code>sudo gdebi nombredelpaquete.deb</code>.  

Paso 2: Responda que desea instalarlo pulsando la tecla <code>s</code>.  

Paso 3: El programa queda instalado correctamente.  

Y estos para la instalación con gdebi-gtk en modo gráfico.

<img src="/gecos-team/gecos-doc/wiki/images/gdebi-gtk1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gdebi-gtk2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gdebi-gtk3.png" width="280" alt=" ">

Paso 1: Haga doble clic sobre el fichero <code>.deb</code> descargado y se lanzará gdebi-gtk.  

Paso 2: Haga clic en «Instalar paquete», se resolverán las dependencias automáticamente y comenzará la instalación.  

Paso 3: El programa queda instalado correctamente.  

# Instalación con Centro de software de Lubuntu #

Puede **instalar aplicaciones con el Centro de software de Lubuntu** navegando por sus intuitivos menús. Las aplicaciones disponibles se dividen en categorías: audio/vídeo, herramientas para desarrolladores, educación, fuentes, juegos, gráficos, Internet, oficina, ciencia/ingeniería, sistema, temas, acceso universal y utilidades. También puede buscarlas por su nombre.

Existe una pestaña para comprobar las que ya están instaladas, por otro lado gestionar la instalación y desinstalación con la cesta aplicaciones.

<img src="/gecos-team/gecos-doc/wiki/images/lubuntu1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/lubuntu2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/lubuntu3.png" width="280" alt=" ">

Menú de aplicaciones disponibles para instalar.  

Pestaña de software instalado.  

La cesta de aplicaciones con las aplicaciones pendientes de instalar.  

Para instalar una aplicación, búsquela con a través de las categorías o por su nombre. Márquela para instalar y aplique los cambios.
# Instalación con Synaptic #

Puede **instalar aplicaciones con Synaptic** de manera visual. Su uso es muy sencillo y con apenas unos clics puede instalar software a partir de un gran catálogo de aplicaciones disponible.

Instalaremos <code>p7zip</code>, el mismo programa que en el ejemplo de <code>apt-get</code>.

<img src="/gecos-team/gecos-doc/wiki/images/synaptic1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/synaptic2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/synaptic3.png" width="280" alt=" ">

Paso 1: Abra Synaptic desde el menú «Preferencias» y «Gestor de paquetes Synaptic».  

Paso 2: Haga clic en buscar y escriba el nombre del software o palabras clave. En este caso <code>p7zip</code>.  

Paso 3: Haga clic derecho sobre el paquete y luego en «Marcar para instalar».  

<img src="/gecos-team/gecos-doc/wiki/images/synaptic4.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/synaptic5.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/synaptic6.png" width="280" alt=" ">

Paso 4: Haga clic en «Aplicar».  

Paso 5: Le pedirá confirmación.  

Paso 6: El programa quedará instalado.  

Y ahora lo desinstalaremos.

<img src="/gecos-team/gecos-doc/wiki/images/synaptic7.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/synaptic8.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/synaptic9.png" width="280" alt=" ">

Paso 1: Introduzca el nombre del paquete a desinstalar en el buscador, en este caso <code>p7zip</code> y aparecerá en pantalla.  

Paso 2: Haga clic derecho y elija «Marcar para desinstalar».  

Paso 3: Confirme y el programa quedará desinstalado.  
