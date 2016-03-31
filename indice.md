# Manual técnico de GECOS #

Con este **manual técnico de GECOS** aprenderá a instalar y configurar los puestos de trabajo GECOS.

# ¿Qué es GECOS? #


<img src="/gecos-team/gecos-doc/wiki/images/logo-gecos-v2b.png" width="200" alt="">

**GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**. Se compone de un **sistema operativo** y un numeroso catálogo de aplicaciones -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada [GECOS Centro de Control](https://github.com/gecos-team/gecos-doc/wiki/:gecoscc:indice).
# Requisitos #

Existen **dos versiones de GECOS** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá [instalar o desinstalar las aplicaciones](#instalación_de_aplicaciones) que desee.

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

# ¿Cómo conseguir GECOS? #

<WRAP right round download 30%>
[Descargar GECOS v2](http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso)
</WRAP>

**GECOS se encuentra disponible gratuitamente para ser descargado.** En la [dirección de descarga](http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso) encontrará los archivos necesarios para la instalación.

El más importante es el fichero **.iso** que contiene el sistema operativo y las aplicaciones. Se puede [grabar en un DVD](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd) o en una [memoria USB](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_2grabacion_en_una_memoria_usb) y puede instalarlo en tantos ordenadores como desee.

Con la suma de verificación **MD5SUM** podrá comprobar que la descarga ha sido correcta.

# Comprobación de la suma de verificación #

Antes de grabar el fichero **.iso** descargado, es recomendable **comprobar que la suma de verificación** (o //hash// [MD5](https://es.wikipedia.org/wiki/MD5) coincide con la proporcionada en la página de descarga. Esto sirve para verificar que el archivo se ha bajado correctamente.

Si se encuentra en Windows, puede utilizar el programa [MD5summer](http://sourceforge.net/projects/md5summer/) [(enlace directo)](http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download). Este software no requiere instalación, simplemente descárguelo y ejecútelo. Con el menú del programa, busque el directorio donde se encuentra el fichero **.iso**, elija «Create sums», seleccione el fichero con el botón «Add» y haga clic en «OK». El //hash// aparecerá en unos segundos y podrá verificar si coincide con el proporcionado.

Si se encuentra en GNU/Linux, desde la consola vaya al directorio donde tenga el fichero **.iso** y ejecute el siguiente comando: **md5sum nombre-del-fichero.iso**. Compruebe que el //hash// que se muestra coincide con el proporcionado.

En caso de que la suma de verificación no coincida, deberá volver a bajar el fichero **.iso** ya que probablemente hubo un error en la descarga.

# Grabación en un DVD o memoria USB #

**Antes de [probar](#probar_gecos_sin_instalarlo) o [instalar GECOS](#instalacion_de_gecos)** en su equipo, necesita **grabar** en un [DVD](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_1grabacion_en_un_dvd) o [memoria USB](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_2grabacion_en_una_memoria_usb) el fichero **.iso** que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd))

# <a name="probar_gecos_sin_instalarlo"></a>Probar GECOS sin instalarlo


<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/probar-gecos-lite1.png" width="250" alt=" Puede escoger entre probar o instalar GECOS">

Puede **probar GECOS** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que GECOS es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Probar_GECOS_sin_instalarlo))

# <a name="instalacion_de_gecos">Instalación de GECOS

La **instalación de GECOS** es sencilla, un asistente le guiará a través de todo el proceso. Se le pedirá que indique el idioma, en que zona del disco duro se instalará, franja horaria, distribución de teclado y otras opciones. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/instalacion))

# Primer arranque y configuración #


<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-network.png" width="250" alt=" Asistente de Configuración de GECOS">

Cuando haya instalado GECOS en el puesto de trabajo y reinicie por primera vez, se mostrará automáticamente el **Asistente de Configuración de GECOS**. Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Primer_arranque_configuracion))

# <a name="instalación_de_aplicaciones">Instalación de aplicaciones

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Con **GECOS Control Center** puede hacerlo de forma remota. Si desea hacerlo localmente, de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando **apt-get** o **gdebi**. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Instalacion_aplicaciones))

# Migración de datos de aplicaciones #

En esta sección se explican los pasos que debe dar para hacer la **migración de datos de aplicaciones** del sistema anterior al nuevo. Esto incluye cuentas de correo electrónico, datos del navegador web (favoritos, proxy, certificados), documentos, accesos directos y fondos de pantalla. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/MigracionDatosAplicaciones))

# Copias de seguridad #

Realizar **copias de seguridad** periódicas es fundamental para disponer de un respaldo de los datos en caso de pérdida. A continuación se dan unas instrucciones básicas para salvaguardar los datos más importantes. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Copias_Seguridad))

# Actualización del sistema #

Para la **actualización del sistema** a una nueva versión de GECOS deberá seguir estos pasos. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/ActualizacionSistema))

# Solución de problemas #

Durante el uso del sistema se le puede presentar algún problema. A continuación se describen posibles **soluciones a los problemas** más frecuentes:
  * **[Problemas de pantalla](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas_pantalla)**
  * **[Problemas de red](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas_red)**
  * **[Problemas de rendimiento](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas_rendimiento)**
  * **[Problemas de sonido](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas_sonido)**

También le proporcionamos unas nociones de [comandos útiles para diagnóstico](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Comandos para diagnóstico). Para problemas no incluidos en este manual puede consultar la ayuda de cada aplicación (disponible generalmente en el **menú Ayuda** o pulsando la tecla **F1**). También puede preguntar en los [foros](http://www.guadalinex.org/participa/foros).

