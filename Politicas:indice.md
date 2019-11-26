
# Políticas #

Las **políticas** son instrucciones y parámetros que se aplican a un puesto de trabajo (u otros elementos o grupos de ellos) para hacer que se comporten de una manera determinada. GECOS Centro de Control incluye políticas de uso frecuente que pueden ampliarse cuando sea necesario y que permiten:

  * **[Control de puestos](#puestos)**: operaciones con ficheros, usuarios y grupos, lanzamiento de scripts, sincronización de fecha y hora, etc.
  * **[Control de usuarios](#usuarios)**: fondos de escritorio, modificación de menú, lanzadores, panel, navegador web y más.
  * **[Control de software](#software)**: actualizaciones automáticas, instalación y desinstalación de aplicaciones, configuraciones especiales y fuentes de software.
  * **[Control de redes](#redes)**: configuración de conexiones.
  * **[Control de impresoras](#impresoras)**: configuración de impresión.
  * **[Otras](#otras)**: políticas usadas internamente por GECOS.

GECOS es software libre. Usted puede desarrollar nuevas políticas o adaptar las existentes. Finalmente se explica cómo preparar lotes de políticas y consultar su estado de ejecución.

# <a name="concepto"/>Conceptos #

Además del término **política** definido anteriormente, durante la gestión de su parque informático con GECOS Centro de Control se encontrará con una serie de **conceptos** que conviene conocer. A continuación se explican los más importantes.

<table class="tg">
  <tr>
    <th class="tg-yw4l">Nodo (Workstation)</th>
    <th class="tg-yw4l">Usuario (User)</th>
  </tr>
  <tr>
    <td class="tg-yw4l">Un <b>nodo</b> es un puesto de trabajo. El [Asistente de Configuración de GECOS](https://github.com/gecos-team/gecos-doc/wiki/firstboot) instala automáticamente el cliente necesario y lo configura para que el puesto de trabajo se conecte con el servidor periódicamente y revise la lista de políticas asignadas.</td>
    <td class="tg-yw4l">Un <b>usuario</b> es una persona que utiliza un puesto de trabajo de manera habitual, en exclusiva o compartido. Se identifican localmente en cada puesto de trabajo, o contra un sistema central de tipo LDAP o Directorio Activo.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Idempotencia (Idempotence)</td>
    <td class="tg-yw4l">«Desvigilancia»</td>
  </tr>
  <tr>
    <td class="tg-yw4l">El término <b>idempotencia</b> hace referencia a que toda política se aplica y luego se supervisa que se cumple mientras esté asignada al puesto de trabajo o grupo. Si la política implica, por ejemplo, una instalación de paquetes o la creación de un fichero, cada vez que la runlist se ejecute, Chef comprobará que el estado de esos paquetes o ficheros es el correcto. Si no es así, volverá a instalar los paquetes o a crear los ficheros para hacer cumplir la política.</td>
    <td class="tg-yw4l">La «<b>desvigilancia</b>» se produce cuando se retira una política. La acción que dicha política hubiera hecho sobre el puesto de trabajo o grupo <b>no es revertida</b>, la política deja de aplicarse simplemente. Si se quisiera revertir lo que hizo la política, habría que preparar una que hiciera justo lo contrario. Por ejemplo, si ha aplicado una política para instalar un paquete de software y quiere desinstalarlo, no basta con retirar la política de instalación, tiene que crear una que desinstale dicho paquete.</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Lista de ejecución (Runlist)</td>
    <td class="tg-yw4l">Grupos (Groups)</td>
  </tr>
  <tr>
    <td class="tg-yw4l">La <b>lista de ejecución</b> contiene las políticas que un puesto de trabajo tiene asignadas y que se ejecutarán con periodicidad.</td>
    <td class="tg-yw4l">Un <b>grupo</b> se compone de varios puestos de trabajo que tengan un mismo perfil para facilitar su gestión. Los puestos de trabajo tienen prioridad sobre los grupos.</td>
  </tr>
</table>

# Políticas disponibles #

**Si está haciendo pruebas y desea aplicar inmediatamente las políticas a un puesto de trabajo, puede hacerlo desde la consola de ese puesto con el comando: ''sudo chef-client''

Las **políticas disponibles** sirven para controlar puestos, usuarios, grupos, unidades organizativas, impresoras, almacenamientos remotos y configuraciones de software. Cada pocos minutos, los puestos de trabajo preguntan al servidor qué políticas deben ser aplicadas y las ejecutan.

Los **puestos de trabajo tienen prioridad sobre los grupos** y unidades organizativas. Una política puede aplicarse a un grupo y también a uno de sus puestos de trabajo, pero si se han configurado con parámetros distintos se aplicarán los del puesto. En el caso de que sean listas de parámetros, se fusionarán ambas.

<table class="tg">
  <tr>
    <th class="tg-031e"><img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-politicas.png" width="280" alt=" ">
</th>
    <th class="tg-yw4l"><img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-politicas1.png" width="280" alt=" ">
</th>
    <th class="tg-yw4l"><img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-politicas2.png" width="280" alt=" ">
</th>
  </tr>
  <tr>
    <td class="tg-031e">Los elementos cuentan con una pestaña «políticas» donde se enumeran las que están disponibles.</td>
    <td class="tg-yw4l">Puede navegar por el listado de varias páginas o utilizar el buscador...</td>
    <td class="tg-yw4l">... escoger la que desee y rellenar su asistente. Tras ello tendrá que encolarla.</td>
  </tr>
</table>

A continuación se detallan las políticas y una descripción con las acciones que realizan. Puede encontrar información adicional sobre cómo usarlas en la página de cada política.

**Aplicar una política a un puesto de trabajo hace que se comporte de una manera determinada. Dejar de aplicar esa política, no lo devuelve a su estado anterior.** Por ejemplo, si aplica a un puesto de trabajo una política que instala cierto software, se controlará que sigue instalado cada vez que ejecute su «Lista de ejecución» o Runlist. Si elimina esta política de este puesto de trabajo, el software seguirá instalado, aunque dejará de supervisarse su estado. Si se desea desinstalar el software, tendría que usar una política específica para ello.

# <a name="puestos"/>Control de puestos #

| Política  | Descripción |
|-----------|-------------|
| **[auto_updates](https://github.com/gecos-team/gecos-doc/wiki/Politicas:auto_updates)**           | Proporciona **actualizaciones automáticas** en el equipo indicado. |
| **[boot_lock](https://github.com/gecos-team/gecos-doc/wiki/Politicas:boot_lock)**                           | Bloqueo de seguridad del **gestor de arranque** (GRUB2) . |
| **[cert](https://github.com/gecos-team/gecos-doc/wiki/Politicas:cert)**                           | Permite la **gestión de certificados digitales** al equipo indicado. |
| **[Date/Time_Manager](https://github.com/gecos-team/gecos-doc/wiki/Politicas:tz_date)**    | **Sincroniza** la fecha y hora con un servidor de tiempo NTP. |
| **[local_admin_users](https://github.com/gecos-team/gecos-doc/wiki/Politicas:local_admin_users)** | Da **privilegios de administrador** a los usuarios indicados. |
| **[local_file](https://github.com/gecos-team/gecos-doc/wiki/Politicas:local_file)**               | Hace operaciones con **ficheros** locales. |
| **[local_groups](https://github.com/gecos-team/gecos-doc/wiki/Politicas:local_groups)**           | Hace operaciones con **grupos** locales. |
| **[local_users](https://github.com/gecos-team/gecos-doc/wiki/Politicas:users)**                | Hace operaciones con **usuarios** locales. |
| **[power_conf](https://github.com/gecos-team/gecos-doc/wiki/Politicas:power_conf)**               | Establece la **frecuencia** de la CPU y el apagado automático. |
| **[remote_control](https://github.com/gecos-team/gecos-doc/wiki/Politicas:remote_control)**     | Permite el **control remoto** al equipo indicado para tareas de soporte. |
| **[remote_shutdown](https://github.com/gecos-team/gecos-doc/wiki/Politicas:remote_shutdown)**     | Permite el **apagado remoto** al equipo indicado. |
| **[Scripts_Launch](https://github.com/gecos-team/gecos-doc/wiki/Politicas:scripts_launch)**     | Permite el **lanzamiento de scripts** durante el arranque o apagado del sistema. |
| **[ttys](https://github.com/gecos-team/gecos-doc/wiki/Politicas:ttys)**     | Permite el **bloqueo de terminales** para quioscos. |


# <a name="usuarios"/>Control de usuarios #


| Política                                                                                                   | Descripción                                                                                                                                                     |
|------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **[desktop_background](https://github.com/gecos-team/gecos-doc/wiki/Politicas:desktop_background)**         | Establece un **fondo** de escritorio. |                                                                                                                       |
| **[desktop_control](https://github.com/gecos-team/gecos-doc/wiki/Politicas:desktop_control)**               | Añade o elimina microaplicaciones al **panel de control**. |                                                                                                  |
| **[desktop_menu](https://github.com/gecos-team/gecos-doc/wiki/Politicas:desktop_menu)**                     | Modifica las entradas del **menú de aplicaciones**. |                                                                                                         |
| **[email_client](https://github.com/gecos-team/gecos-doc/wiki/Politicas:email_client)** (OBSOLETA)          | Establece la configuración de una cuenta de **correo electrónico**. |                                                                                         |
| **[email_setup](https://github.com/gecos-team/gecos-doc/wiki/Politicas:email_setup)**                       | Establece la configuración de una cuenta de **correo electrónico**. |                                                                                         |
| **[file_browser](https://github.com/gecos-team/gecos-doc/wiki/Politicas:file_browser)**                     | Configura el **navegador de archivos**. |                                                                                                                     |
| **[folder_sharing](https://github.com/gecos-team/gecos-doc/wiki/Politicas:folder_sharing)**                 | Establece si un usuario puede o no **compartir recursos** en red. |                                                                                           |
| **[folder_sync](https://github.com/gecos-team/gecos-doc/wiki/Politicas:folder_sync)**                       | **Sincroniza** los contenidos locales de un usuario con una unidad en red. |                                                                                  |
| **[im_client](https://github.com/gecos-team/gecos-doc/wiki/Politicas:im_client)**                           | Establece la configuración de una cuenta de **mensajería instantánea**. |                                                                                     |
| **[screensaver](https://github.com/gecos-team/gecos-doc/wiki/Politicas:screensaver)**                       | Establece un **salvapantallas**, el retardo y si hay bloqueo con contraseña. |                                                                                |                                                            |
| **[shutdown_options](https://github.com/gecos-team/gecos-doc/wiki/Politicas:shutdown_options)**             | Establece las acciones disponibles al intentar **apagar** el puesto de trabajo. |                                                                             |
| **[storage_can_view](https://github.com/gecos-team/gecos-doc/wiki/Politicas:storage_can_view)**             | Establece para un usuario o grupo la visibilidad de un **[almacenamiento remoto](https://github.com/gecos-team/gecos-doc/wiki/elementos#Almacenamientos)**.   |
| **[user_alerts](https://github.com/gecos-team/gecos-doc/wiki/Politicas:user_alerts)**                       | Establece **mensajes de alerta** para el usuario. |                                                                                                           |
| **[user_apps_autostart](https://github.com/gecos-team/gecos-doc/wiki/Politicas:user_apps_autostart)** | Añade **aplicaciones al inicio**. |                                                                                                                                 |
| **[user_launchers](https://github.com/gecos-team/gecos-doc/wiki/Politicas:user_launchers)**                 | Establece **lanzadores de aplicaciones** en el escritorio. |                                                                                                  |
| **[user_modify_nm](https://github.com/gecos-team/gecos-doc/wiki/Politicas:user_modify_nm)**                 | Establece **Permisos de red** al usuario. |                                                                                                                   |
| **[user_mount](https://github.com/gecos-team/gecos-doc/wiki/Politicas:user_mount)**                         | Establecer si un usuario puede o no acceder a **unidades de almacenamiento externas**. |                                                                      |
| **[web_browser](https://github.com/gecos-team/gecos-doc/wiki/Politicas:web_browser)**                       | Define favoritos, página de inicio, plugins, certificados y diversas opciones de **configuración del navegador**. |                                           |


# <a name="software"/>Control de software #

| Política                                                                                       | Descripción                                                                                                                                                                                |
|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **[software_sources](https://github.com/gecos-team/gecos-doc/wiki/Politicas:software_sources)**         | Añade o elimina **repositorios de software**. |                                                                                                                                            |
| **[package](https://github.com/gecos-team/gecos-doc/wiki/Politicas:package)**                  |  Instala o desinstala **paquetes** de software. |                                                                                                                                          |
| **[package_profile](https://github.com/gecos-team/gecos-doc/wiki/Politicas:package_profile)**   | Instala o desinstala **paquetes** de software. |                                                                                                                                           |
| **[app_config](https://github.com/gecos-team/gecos-doc/wiki/Politicas:app_config)**             | Establece **configuraciones especiales** para determinadas aplicaciones. |                                                                                                                 |
| **[available_repositories](https://github.com/gecos-team/gecos-doc/wiki/Politicas:repository_can_view)** | Establece para un puesto de trabajo, unidad organizativa o grupo la visibilidad de un **[repositorio de software](https://github.com/gecos-team/gecos-doc/wiki/elementos#Repositorio)**. | |

# <a name="redes"/>Control de redes #

| Política                                                                             | Descripción                                        |
|--------------------------------------------------------------------------------------|----------------------------------------------------|
| **[network](https://github.com/gecos-team/gecos-doc/wiki/Politicas:network)**         | Configura las **conexiones de red**. |             |
| **[forticlientvpn](https://github.com/gecos-team/gecos-doc/wiki/Politicas:forticlientvpn)**    | Configura una **conexión VPN**. |                  |
| **[mobile_broadband](https://github.com/gecos-team/gecos-doc/wiki/Politicas:mobile_broadband)** | Configura una **conexión de banda ancha móvil**. | |
|                                                                                      |                                                    |
|                                                                                      |                                                    |

# <a name="impresoras"/>Control de impresoras #

| Política                                                                      | Descripción                                                                                                                                                                 |
|-------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **[printers](https://github.com/gecos-team/gecos-doc/wiki/Politicas:printer_can_view)** | Establece para un puesto de trabajo, unidad organizativa o grupo la visibilidad de una **[impresora](https://github.com/gecos-team/gecos-doc/wiki/elementos#impresora)**. | |

# <a name="otras"/>Otras #

Estas **otras políticas** son utilizadas durante la configuración del puesto de trabajo o por otras políticas.

| Política            | Descripción                                              |
|---------------------|----------------------------------------------------------|
| **chef**            | Configura la **conexión con Chef**. |                    |
| **gcc**             | Configura la **conexión con GECOS** Centro de Control. | |
| **gsettings**       | Modifica el **valor de las claves** de gsettings. |      |
| **sssd**            | Configura el **SSSD**. |                                 |
| **system_services** | Arranca **servicios** del sistema. |                     |


# <a name="expansion_variables"/>Expansión de variables #

En ciertos campos de algunas políticas, se pueden introducir variables que cuyo valor será alterado durante la ejecución de la política. Como ejemplo de esto, imagine que tiene un usuario con los siguientes datos:
* Nombre: Pepe
* Apellidos: Perez Gonzalez
* Nombre de usuario: pperez
* Email: p.perez.gonzalez@organizacion.com

Ese usuario trabaja en un puesto llamado: pccontabilidad001.

Dado este usuario, usted podría utilizar la variable de expasión %user% y su valor se sustituiría por "pperez". O podría utilizar %email% y su valor se sutituiría por "p.perez.gonzalez@organizacion.com".

Las variables de expasión que existen actualmente son:


| Variable            | Descripción                                                | Ejemplo                           |
|---------------------|------------------------------------------------------------|-----------------------------------|
| **%user%**          | Nombre de usuario.                                         | pperez                            |
| **%firstName%**     | Nombre propio del usuario.                                 | Pepe                              |
| **%lastName%**      | Apellidos del usuario.                                     | Perez Gonzalez                    |
| **%email%**         | Email del usuario.                                         | p.perez.gonzalez@organizacion.com |
| **%emailUser%**     | Parte de la dirección de email que corresponde al usuario. | p.perez.gonzalez                  |
| **%emailDomain%**   | Parte de la dirección de email que corresponde al dominio. | organizacion.com                  |
| **%station%**       | Nombre del puesto de trabajo.                              | pccontabilidad001                 |

Además, pueden usarse las variables de entorno como variables de expansión. Por motivos de seguridad sólo pueden usarse las siguientes variables de entorno:


| Variable            | Ejemplo                                                                |
|---------------------|------------------------------------------------------------------------|
| **%TERM%**          | xterm-256color                                                         |
| **%LS_COLORS%**     | rs=0:di=01                                                             |
| **%PATH%**          | /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin |
| **%LANG%**          | es_ES.UTF-8                                                            |
| **%HOME%**          | /root                                                                  |
| **%MAIL%**          | /var/mail/root                                                         |
| **%LOGNAME%**       | root                                                                   |
| **%USERNAME%**      | root                                                                   |
| **%SUDO_USER%**     | root                                                                   |
| **%SUDO_UID%**      | 0                                                                      |
| **%SUDO_GID%**      | 0                                                                      |
| **%SHELL%**         | /bin/bash                                                              |



# <a name="ejecutar"/>Ejecutar cambios #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-cola.png" width="300" alt="">

Todas las políticas cuyos parámetros son rellenados y guardados a través del asistente, se van acumulando a la espera de que se pulse el botón «**Ejecutar cambios**». 

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-ejecutarcambios.png" width="150" alt="">


Al pulsarlo aparecerá una pantalla donde podrá descartar aquellas políticas que en último momento decida que no deben ejecutarse. Una vez haya hecho los cambios pertinentes y tenga la lista definitiva, pulse en «Ejecutar cambios» para encolarlas y serán aplicadas en los puestos de trabajo en los próximos minutos.

A continuación puede preparar otro lote de políticas si lo desea.

# <a name="consultar"/>Consultar estado #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-eventoscola.png" width="300" alt="">

Puede consultar el estado de las políticas de cada puesto/grupo/unidad, si se han aplicado, han fallado o están pendientes a través de unos informes gráficos. Lea más sobre esto en la sección de «[Informes](https://github.com/gecos-team/gecos-doc/wiki/Informes)».

Además, existen logs de la ejecución de las políticas por los puestos de trabajo y otras acciones. Se encuentran en el directorio ''/var/log/chef/'' de cada puesto.
