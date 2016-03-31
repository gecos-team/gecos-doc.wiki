## Opción 2: Grabación en una memoria USB
<WRAP right round info 40%>
No basta con arrastrar el fichero ''.iso'' a la memoria USB, debe hacer una **copia byte a byte** con un programa especial.
</WRAP>
La otra opción es **grabar en una memoria USB** el fichero ''.iso'' descargado. Su pendrive debe tener suficiente capacidad de almacenamiento y su ordenador debe poder arrancar desde USB, sino no le servirá (vea más abajo cómo saber si su ordenador tiene esta funcionalidad). Necesitará hacer una **copia byte a byte** en el dispositivo.

Tenga cuidado, el **contenido de la memoria USB será borrado** de manera irrecuperable. A la hora de seleccionar el dispositivo en el que hará la grabación, **asegúrese de que ha escogido la memoria USB y no otro**.
<WRAP right round important 40%>
Cualquier **dato** que haya en la memoria USB será **eliminado**.
</WRAP>
Si se encuentra en Windows, puede usar uno de los siguientes programas:
  * [Universal USB Installer](http://www.pendrivelinux.com/universal-usb-installer-easy-as-1-2-3/)
  * [Netbootin](http://unetbootin.sourceforge.net)
  * [Linux Live USB Creator](http://www.linuxliveusb.com/en/download)

Si se encuentra en GNU/Linux, puede usar **ImageWriter** (instálelo con ''sudo apt-get install usb-imagewriter'') o **UNetbootin** (''sudo apt-get install unetbootin'').

A continuación se explica el procedimiento para UNetbootin.

<img src="/gecos-team/gecos-doc/wiki/images/unetbootin1.png" width="280" alt=" |">
<img src="/gecos-team/gecos-doc/wiki/images/unetbootin2.png" width="280" alt=" |">
<img src="/gecos-team/gecos-doc/wiki/images/unetbootin3.png" width="280" alt=" |">

Paso 1: Escoja la opción DiscoImagen con el parámetro «ISO» y seleccione el fichero ''.iso'' que haya descargado. En «Tipo» indique «Unidad USB» y elija la «Unidad» perteneciente a la memoria USB.  

Paso 2: El proceso tomará unos minutos.  

Paso 3:  La creación de la memoria USB ha acabado. Puede escoger entre reiniciar ahora y arrancar con la memoria USB o más adelante.  

Una vez haya creado la memoria USB, insértela en su ordenador, reinicie y espere a que arranque.

<WRAP center round info 90%>
**¿Cómo saber si el ordenador es capaz de arrancar por USB?**

Para averiguar si su ordenador tiene la capacidad de arrancar desde USB, deberá entrar en la BIOS (explicado en la sección «[¿Cómo arrancar desde DVD?](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd)»). Si en las opciones de arranque aparece USB, es que su ordenador puede hacerlo. Dele prioridad en la lista al puerto USB y deje la unidad de DVD y disco duro más abajo. Cuando haya acabado de instalar el sistema operativo, si lo desea debería volver a entrar en la BIOS para dejar la secuencia de arranque como estaba.
</WRAP>

<WRAP center round info 90%>
**¿Cómo arrancar por USB?**

Una vez haya activado el arranque por USB en el paso anterior y disponga de la memoria USB creada, insértela en el puerto USB y reinicie el ordenador. En unos instantes debería aparecer un menú con las opciones «**Probar**» e «**Instalar**». Escoja la que prefiera.
</WRAP>