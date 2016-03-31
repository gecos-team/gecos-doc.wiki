# Primer arranque y configuración #

Cuando haya instalado GECOS en el puesto de trabajo y reinicie, podrá configurarlo a través del **Asistente de Configuración de GECOS** disponible en el menú «Administración». Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS.

El asistente se compone de las siguientes fases:
  * **[Configurar la red](#Configurar la red)**: es necesario que el equipo esté conectado a la red.
  * **[Autoconfiguración](#Autoconfiguración)**: simplifique la configuración del puesto de trabajo automatizando el proceso.
  * **[Sincronizar la fecha](#Sincronizar la fecha)**: los puestos de trabajo y el servidor GECOS deben estar sincronizados.
  * **[Nombre del puesto de trabajo](#Nombre del puesto de trabajo)**: un nombre descriptivo para el puesto.
  * **[Seleccionar método de identificación](#Seleccionar método de identificación)**: puede ser con un servidor compatible con LDAP o Directorio Activo.
  * **[Enlazar el puesto de trabajo a GECOS Centro de Control](#Enlazar el puesto de trabajo a GECOS Centro de Control)**: vinculación al servidor para que el equipo pueda ser controlado de manera remota.
  * **[Gestionar usuarios locales](#Gestionar usuarios locales)**: añada, modifique o elimine usuarios en el equipo.
  * **[Instalar software](#Instalar software)**: puede instalar software ahora o más tarde desde el servidor GECOS.

<WRAP center round info 90%>
Si en algún momento necesitara relanzar el asistente, este se encuentra en ''/usr/bin/gecos-config-assistant''. También en la opción «GECOS Config Assistant» del menú «Administración».
</WRAP>

# Actualización del asistente #

Si quiere asegurarse de que cuenta con la versión más reciente del Asistente de Configuración de GECOS, puede **actualizar el asistente** presionando el botón que aparece en la zona inferior izquierda. Es necesario reabrir el asistente para que los cambios surtan efecto.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-update.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-update2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-update3.png" width="280" alt=" ">

Paso 1: En la esquina inferior izquierda, haga clic en «Actualizar este asistente».

Paso 2: Le solicitará confirmación para actualizar.

Paso 3: Le pedirá que cierre y vuelva a abrir el asistente. Se encuentra en el menú de aplicaciones, en «Administración».

# <a name="Configurar la red"/>Configurar la red #

El puesto de trabajo debe estar conectado a la **red** para poder ser configurado correctamente. Si hay un DHCP disponible, la red se configurará automáticamente. Si no, es posible especificar los parámetros en esta pantalla.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-network.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-network2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-network3.png" width="280" alt=" ">

Paso 1: Pantalla de configuración de la red.

Paso 2: Escoja el tipo de red y pulse en «Añadir» o «Editar». 

Paso 3: En este caso se configura una red cableada con modo DHCP automático.  |

# <a name="Autoconfiguración "/>Autoconfiguración #

Si ha creado un fichero de **autoconfiguración** desde [GECOS Centro de Control](https://github.com/gecos-team/gecos-doc/wiki/editor_configuracion), puede indicar la URL para que el puesto de trabajo GECOS capture la configuración. Esta URL tiene el formato <code>http://GECOS-SERVER/auth/config/</code>. Por seguridad, le pedirá el usuario y contraseña de administrador de GECOS Centro de Control para poder bajarse la autoconfiguración.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auto.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auto2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auto3.png" width="280" alt=" ">

Paso 1: Pantalla de autoconfiguración.

Paso 2: Al pulsar en «Aplicar» se le\\ solicitará el usuario y contraseña\\ para acceder al fichero.

Paso 3: El fichero de autoconfiguración queda descargado.

Si realiza este paso, en las siguientes pantallas aparecerán los datos de autoconfiguración que haya indicado, facilitando el proceso.
# <a name="Sincronizar la fecha"/>Sincronizar la fecha #

Es necesario que la **fecha y hora** del servidor GECOS y de los puestos estén sincronizadas, para ello puede usar un servidor de tiempo NTP.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-ntp.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-ntp2.png" width="280" alt=" ">

Paso 1: Pantalla de sincronización de fecha\\ y hora.

Paso 2: Indique un servidor de tiempo NTP.

# <a name="Nombre del puesto de trabajo"/>Nombre del puesto de trabajo #

El **nombre del puesto de trabajo** le servirá posteriormente para identificarlo en el servidor GECOS (por ejemplo: PC de recepción, Puesto 4 en Aula 1, etc). Puede escribir un texto de su elección, que será almacenado y enviado al servidor GECOS. No es necesario indicar marcas o modelos de ordenador, puesto que esta información es inventariada automáticamente por GECOS. 

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-label.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-label2.png" width="280" alt=" ">

Paso 1: Pantalla para el nombre\\ del puesto de trabajo. 

Paso 2: Escriba el nombre.

# <a name="Enlazar el puesto de trabajo a GECOS Centro de Control" />Enlazar el puesto de trabajo a GECOS Centro de Control #

Para **enlazar el puesto de trabajo a GECOS Centro de Control** debe indicar su ubicación así como un nombre y contraseña de administrador.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-link.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-link2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-link3.png" width="280" alt=" ">

Paso 1: Pantalla para el enlace a GECOS Centro de Control. 

Paso 2: Marque la casilla si quiere enlazarlo.

Paso 3: Rellene los campos URL de GECOS CC y admin y contraseña del mismo.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-link4.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-link5.png" width="280" alt=" ">

Paso 4: Elija la unidad organizativa donde\\ incluir al puesto. 

Paso 5:  El puesto queda vinculado.

Si no encuentra el certificado se le pedirá que indique la URL donde se encuentra. Si este puesto ya existe en GECOS Centro de Control, marque «Enlazar a un puesto existente» y elíjalo del listado que aparece.

Si más adelante quiere **desvincular** este puesto de trabajo del servidor GECOS, lance el asistente y desmarque la casilla de vinculación.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-unlink.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-unlink2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-unlink3.png" width="280" alt=" ">

Paso 1: Pantalla para desvincular de GECOS CC.

Paso 2: Marque la casilla si quiere desvincularlo. 
Paso 3: El puesto queda desvinculado.  

# <a name="Seleccionar método de identificación"/>Seleccionar método de identificación #

Los usuarios del puesto de trabajo podrán **identificarse** -si es conveniente- contra un servidor compatible con **LDAP** o contra un **Directorio Activo**. Debe elegir si desea identificar a los usuarios contra uno de estos servicios. En lugar de rellenar todos los datos del método de identificación manualmente, se recomienda usar el [editor de autoconfiguración](https://github.com/gecos-team/gecos-doc/wiki/editor_configuracion) incluido en el servidor GECOS. Si ya cargó el fichero de autoconfiguración al comienzo del asistente, deberían aparecer los datos automáticamente.

Necesitará las credenciales de su Directorio para vincular un equipo. Verifique que los datos son correctos y continúe con el asistente.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auth.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auth2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auth3.png" width="280" alt=" ">

Paso 1: Pantalla para la selección del método de identificación.  

Paso 2: Puede escoger entre LDAP y rellenar URL, la base de búsquedas para usuarios y grupos, el DN de conexión y la clave para conexión.  

Paso 3: O Directorio Activo y rellenar dominio y grupo de trabajo.

# <a name="Gestionar usuarios locales"/>Gestionar usuarios locales #

Si no utiliza un sistema centralizado de validación de usuarios (LDAP o Directorio Activo) puede **gestionar usuarios** manualmente desde esta pantalla. También puede eliminar cualquier usuario no deseado que haya sido preinstalado en el equipo, o hacer modificaciones (por ejemplo cambiar la contraseña). 

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-users.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-users2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-users3.png" width="280" alt=" ">

Paso 1: Se muestran los usuarios existentes, puede hacer cambios, eliminar o crear otros.  

Paso 2: Probamos a crear un nuevo usuario.

Paso 3: El usuario queda añadido. 

# <a name="Instalar software"/>Instalar software #

Puede **instalar software** manualmente desde el gestor de paquetes, si no quiere utilizar las facilidades que le proporciona GECOS Centro de Control. En general es mucho más sencillo hacerlo a posteriori desde dicha interfaz web con la política [package](https://github.com/gecos-team/gecos-doc/wiki/politicas). 

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-install.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-install2.png" width="280" alt=" ">

Paso 1: Pantalla para la instalación de software\\ adicional. 

Paso 2: Escoja los paquetes a instalar\\ y aplique los cambios.  

# Aplicar cambios #

Finalmente, deberá **aplicar los cambios** y **reiniciar** el puesto de trabajo para que la configuración se guarde. Cuando el puesto de trabajo inicie y se identifique como usuario, deberá salir la pantalla de bienvenida de GECOS.

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-apply1.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-apply2.png" width="280" alt=" ">
<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-apply3.png" width="280" alt=" ">

Paso 1: Aplicando la configuración. 

Paso 2: El puesto de trabajo queda configurado.  

Paso 3: Pero es necesario reiniciar. Hágalo y al iniciar verá esta pantalla.  

Si revisa la interfaz de GECOS Centro de Control, podrá ver el puesto de trabajo dentro de la unidad organizativa elegida.
<WRAP right round info 40%>
Para controlar los puestos de trabajo consulte «[Manual de GECOS Centro de Control](https://github.com/gecos-team/gecos-doc/wiki/:gecoscc:indice)»
</WRAP>

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-gecoscc2.png" width="280" alt=" ">

El puesto de trabajo aparece en GECOS CC.  

Si ocurriera algún error puede consultar la traza en el fichero ''/tmp/chef-solo''.
