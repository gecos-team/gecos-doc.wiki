# Manual de GECOS Centro de Control #

Con este **manual de GECOS Centro de Control** (GECOS CC) aprenderá a administrar los puestos de trabajo de su organización remotamente desde una interfaz web centralizada.

# ¿Qué es GECOS CC? #

<img src="/gecos-team/gecos-doc/wiki/images/Imagen/Logo-gecos-v2b.png" width="200"><br />
**GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**.

Se compone de un [sistema operativo y un numeroso catálogo de aplicaciones](https://github.com/gecos-team/gecos-doc/wiki/indice) -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada **GECOS Centro de Control**.

GECOS Centro de Control es un panel de control simplificado y orientado específicamente a la **gestión de un parque microinformático** típico. Aprovechando la potencia del gestor de despliegues Chef, pero eliminando su complejidad, GECOS Centro de Control hace que los procedimientos habituales de un administrador de microinformática sean intuitivos y eficaces.


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/esquema-gecos.png" width="450"><br />
GECOS Centro de Control evita desplazamientos, incrementa la productividad, facilita la organización de la red, inventaria automáticamente los recursos y monitoriza el despliegue. Las **funcionalidades** de GECOS incluyen: inventariar hardware, gestionar usuarios y permisos, añadir o eliminar software y modificar configuraciones.

Los **servicios que presta GECOS pueden ampliarse o adaptarse con facilidad** gracias a su estructura modular.

# <a name="Requisitos" />Requisitos #

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-yw4l"><br></th>
    <th class="tg-yw4l" colspan="2">Versión Lite<br></th>
    <th class="tg-yw4l" colspan="2">Versión Integral<br></th>
  </tr>
  <tr>
    <td class="tg-yw4l"><br></td>
    <td class="tg-yw4l">Requisitos mínimos</td>
    <td class="tg-yw4l">Requisitos recomendados</td>
    <td class="tg-yw4l">Requisitos mínimos</td>
    <td class="tg-yw4l">Requisitos recomendados</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Procesador</td>
    <td class="tg-yw4l">Intel/AMD con 1 núcleo</td>
    <td class="tg-yw4l">Intel/AMD con 1 núcleo</td>
    <td class="tg-yw4l">Intel/AMD con 1 núcleo</td>
    <td class="tg-yw4l">Intel/AMD con 2 núcleos</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Memoria RAM</td>
    <td class="tg-yw4l">256 MB</td>
    <td class="tg-yw4l">512 MB</td>
    <td class="tg-yw4l">512 MB</td>
    <td class="tg-yw4l">1 GB</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Disco duro</td>
    <td class="tg-yw4l">2 GB</td>
    <td class="tg-yw4l">2 GB</td>
    <td class="tg-yw4l">5 GB</td>
    <td class="tg-yw4l">3 GB</td>
  </tr>
  <tr>
    <td class="tg-yw4l">Tarjeta gráfica</td>
    <td class="tg-yw4l">SVGA</td>
    <td class="tg-yw4l">SVGA ATI, Nvidia o Intel</td>
    <td class="tg-yw4l">Con aceleración 3D y 32 MBNvidia, AMD/ATI, Intel(Modelos del 2006 en adelante)</td>
    <td class="tg-yw4l">Con aceleración 3D y 256 MB<br>Nvidia, AMD/ATI, Intel<br>(Modelos del 2008 en adelante)</td>
  </tr>
</table>


# Instalación de GECOS CC #

| |
|---- |
| {{ :gecoscc:gecoscc-vacia.png?300 Interfaz de GECOS Centro de Control recién instalado.}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-vacia.png" width="300" alt="Interfaz de GECOS Centro de Control recién instalado."><br />
El proceso de **instalación de GECOS Centro de Control** se ha probado en CentOS 6.5. Recuerde que la máquina debe tener unos requisitos mínimos. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Instalaci%C3%B3n_GECOSCC))

# Uso de la interfaz #

Desde la **interfaz** web centralizada podrá definir la autoconfiguración que usarán los puestos de trabajo al vincularse al servidor, visualizar y organizar todos los elementos de la red de su organización, gestionar y aplicar políticas sobre ellos así como analizar los informes generados. Tras la instalación y ejecución de GECOS Centro de Control, su interfaz se encuentra en http://localhost:80/.

| |
|---- |
| {{ :gecoscc:gecoscc-encoladas.png?300 Interfaz de GECOS Centro de Control}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-encoladas.png" width="300" alt="Interfaz de GECOS Centro de Control"><br />
La pantalla principal se compone de cuatro zonas bien diferenciadas. En la izquierda se sitúa el **árbol de elementos** de la red y abajo de éste aparece un **registro de eventos**. En la zona central, ocupando casi todo el espacio, se muestra un **resumen global**. En esta parte también se verán las propiedades del elemento sobre el que esté trabajando en cada momento. En la zona superior derecha de la pantalla se encuentra un menú para acceder a las páginas de gestión de administradores, informes, ayuda y al perfil del usuario actual.

# Administradores #

| |
|---- |
| {{ :gecoscc:gecoscc-admin3.png?300 Control de administradores}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-admin3.png" width="300" alt="Control de administradores"><br />
En esta pestaña situada en la zona superior derecha podrá gestionar los **administradores** de GECOS Centro de Control. Existen tres tipos con capacidades distintas. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/administradores))
# Autoconfiguración #

Para simplificar el [primer arranque y configuración](https://github.com/gecos-team/gecos-doc/wiki/Primer_arranque_configuracion) tras la instalación de GECOS en los puestos de trabajo, en GECOS Centro de Control dispone de un editor de **autoconfiguración** que permite almacenar parámetros comunes para descargarlos en los puestos de trabajo a través de la red. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Autoconfig))

# Elementos #

| |
|---- |
| {{ :gecoscc:elementos.png?300 Elementos que se pueden añadir}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/elementos.png" width="300" alt="Elementos que se pueden añadir"><br />
Los **elementos** disponibles en GECOS Centro de Control se clasifican en los siguientes tipos:

  * **[Puestos de trabajo](https://github.com/gecos-team/gecos-doc/wiki/Elementos#Puestos)**: las máquinas donde se identifican y trabajan los usuarios. Estos elementos son creados automáticamente cuando un puesto de trabajo se vincula con GECOS Centro de Control.
  * **[Usuarios](https://github.com/gecos-team/gecos-doc/wiki/Elementos#Usuarios)**: las personas que pueden identificarse y trabajar en los puestos de trabajo.
  * **[Unidades organizativas](https://github.com/gecos-team/gecos-doc/wiki/Elementos#unidades-organizativas)**: estructura que contiene a los demás elementos.
  * **[Grupos](https://github.com/gecos-team/gecos-doc/wiki/Elementos#Grupos)**: estructura para organizar elementos que compartan alguna característica.
  * **[Impresoras](https://github.com/gecos-team/gecos-doc/wiki/Elementos#Impresoras)**: dispositivos de impresión.
  * **[Almacenamientos remotos](https://github.com/gecos-team/gecos-doc/wiki/Elementos#Almacenamientos)**: sistemas de almacenamiento en red.
  * **[Repositorios de software](https://github.com/gecos-team/gecos-doc/wiki/Elementos#Repositorios)**: catálogos de aplicaciones para su uso por los puestos de trabajo.

Puede organizarlos a su vez en unidades organizativas y grupos conformando un árbol. Podrá aplicar políticas sobre ellos individualmente o sobre conjuntos de ellos. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Elementos))
# Políticas #

| |
|---- |
| {{ :gecoscc:políticas:gecoscc-filebrowser.png?300 Ejemplo de política}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/políticas/gecoscc-filebrowser.png" width="300" alt="Ejemplo de política"><br />
Las **políticas** son instrucciones y parámetros que se aplican a un puesto de trabajo (u otros elementos o grupos de ellos) para hacer que se comporten de una manera determinada. Están clasificadas en:

  * **[Control de puestos](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#puestos)**: fondos de escritorio, operaciones con ficheros, usuarios y grupos, lanzamiento de scripts, sincronización de fecha y hora, etc.
  * **[Control de usuarios](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#usuarios)**: modificación de menú, lanzadores, panel, navegador web y más.
  * **[Control de software](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#software)**: actualizaciones automáticas, instalación y desinstalación de aplicaciones, configuraciones especiales y fuentes de software.
  * **[Control de redes](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#redes)**: configuración de conexiones.
  * **[Control de impresoras](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#impresoras)**: configuración de impresión.
  * **[Visibilidad](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas)**: control de la visibilidad de impresoras, repositorios, almacenamientos externos por otros elementos.
  * **[Otras](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#otras)**: políticas usadas internamente por GECOS.

GECOS es software libre. Usted puede desarrollar nuevas políticas o adaptar las existentes. Durante la gestión de su parque informático con GECOS Centro de Control se encontrará con una serie de [conceptos](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas#Conceptos) que conviene conocer. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/politicasPoliticas))

# Eventos y cola #

| |
|---- |
| {{ :gecoscc:gecoscc-eventoscola.png?300}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-eventoscola.png" width="300" alt=""><br />
GECOS Centro de Control mantiene un registro de **eventos y cola** visible en la parte inferior izquierda de la interfaz. Podrá ver las políticas, los elementos a los que afectan y su estado.

Dispone de dos botones, uno para actualizar el progreso y otro para ampliar la zona a pantalla completa. Si pulsa en este último, podrá observar el registro con todos sus campos y una serie de filtros que le ayudarán a conocer de un vistazo el estado de la red. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Tareas))

# Informes #

| |
|---- |
| {{ :gecoscc:gecoscc-informe.png?300}}| 
<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/gecoscc-informe.png" width="300" alt=""><br />
GECOS Centro de Control genera **informes** con el listado de usuarios o estaciones de trabajo existentes. Solo los **superusuarios** tienen acceso a los distintos informes.


Puede exportar los datos de los informes en formato **CSV** para analizarlos con la aplicación que prefiera. Este formato puede importarse en programas de hoja de cálculo, aunque también puede crear scripts propios si lo prefiere.