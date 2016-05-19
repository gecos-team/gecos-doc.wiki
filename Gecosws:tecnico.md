# Manual técnico de GECOS #

Con este **manual técnico de GECOS** aprenderá a instalar y configurar los puestos de trabajo GECOS.

# ¿Qué es GECOS? #

<img src="/gecos-team/gecos-doc/wiki/images/logo-gecos-v2b.png" width="200" alt="">

**GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**. Se compone de un **sistema operativo** y un numeroso catálogo de aplicaciones -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada [GECOS Centro de Control](https://github.com/gecos-team/gecos-doc/wiki/Gecoscc:indice).
# Requisitos #

Existen **dos versiones de GECOS** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá [instalar o desinstalar las aplicaciones](#instalación_de_aplicaciones) que desee.

|                   |  Versión Lite  ||  Versión Integral  ||
------|------|------|------|------|
|                   |  Requisitos mínimos  |  Requisitos recomendados  |  Requisitos mínimos  |  Requisitos recomendados  |
|  Procesador       |  Intel/AMD con 1 núcleo  |  Intel/AMD con 1 núcleo  |  Intel/AMD con 1 núcleo  |  Intel/AMD con 2 núcleos  |
|  Memoria RAM      |  256 MB  |  512 MB  |  512 MB  |  1 GB  |
|  Disco duro       |  2 GB  |  5 GB  |  3 GB  |  5 GB  |
|  Tarjeta gráfica  |  SVGA  |  SVGA ATI, Nvidia o Intel  |  Con aceleración 3D y 32 MB\\ Nvidia, AMD/ATI, Intel\\ (Modelos del 2006 en adelante)  |  Con aceleración 3D y 256 MB\\ Nvidia, AMD/ATI, Intel\\ (Modelos del 2008 en adelante)  |

# ¿Cómo conseguir GECOS? #

<WRAP right round download 30%>
[Descargar GECOS v2](http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso)
</WRAP>

**GECOS se encuentra disponible gratuitamente para ser descargado.** En la [dirección de descarga](http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso) encontrará los archivos necesarios para la instalación.

El más importante es el fichero <code>.iso</code> que contiene el sistema operativo y las aplicaciones. Se puede [grabar en un DVD](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_1grabacion_en_un_dvd) o en una [memoria USB](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_1grabacion_en_un_dvd#opcion_2grabacion_en_una_memoria_usb) y puede instalarlo en tantos ordenadores como desee.

Con la suma de verificación <code>MD5SUM</code> podrá comprobar que la descarga ha sido correcta.

# Comprobación de la suma de verificación #

Antes de grabar el fichero <code>.iso</code> descargado, es recomendable **comprobar que la suma de verificación** (o //hash// [MD5](https://es.wikipedia.org/wiki/MD5)) coincide con la proporcionada en la página de descarga. Esto sirve para verificar que el archivo se ha bajado correctamente.

Si se encuentra en Windows, puede utilizar el programa [MD5summer](https://sourceforge.net/projects/md5summer/) ([enlace directo](http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download)). Este software no requiere instalación, simplemente descárguelo y ejecútelo. Con el menú del programa, busque el directorio donde se encuentra el fichero <code>.iso</code>, elija «Create sums», seleccione el fichero con el botón «Add» y haga clic en «OK». El //hash// aparecerá en unos segundos y podrá verificar si coincide con el proporcionado.

Si se encuentra en GNU/Linux, desde la consola vaya al directorio donde tenga el fichero <code>.iso</code> y ejecute el siguiente comando: <code>md5sum nombre-del-fichero.iso</code>. Compruebe que el //hash// que se muestra coincide con el proporcionado.

En caso de que la suma de verificación no coincida, deberá volver a bajar el fichero <code>.iso</code> ya que probablemente hubo un error en la descarga.

# Grabación en un DVD o memoria USB #

**Antes de [probar](#probar_gecos_sin_instalarlo) o [instalar GECOS](#instalacion_de_gecos|)** en su equipo, necesita **grabar** en un [DVD](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_1grabacion_en_un_dvd) o [memoria USB](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd#opcion_1grabacion_en_un_dvd#opcion_2grabacion_en_una_memoria_usb) el fichero <code>.iso</code> que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/opcion_1grabacion_en_un_dvd))

# Probar GECOS sin instalarlo #


<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/probar-gecos-lite1.png" width="250" alt=" Puede escoger entre probar o instalar GECOS">

Puede **probar GECOS** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que GECOS es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Probar_GECOS_sin_instalarlo))

# Instalación de GECOS #

La **instalación de GECOS** es sencilla, un asistente le guiará a través de todo el proceso. Se le pedirá que indique el idioma, en que zona del disco duro se instalará, franja horaria, distribución de teclado y otras opciones. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/instalacion))

# Primer arranque y configuración #

<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-network.png" width="250" alt=" Asistente de Configuración de GECOS">

Cuando haya instalado GECOS en el puesto de trabajo y reinicie por primera vez, se mostrará automáticamente el **Asistente de Configuración de GECOS**. Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Primer_arranque_configuracion))

# <a name="#instalación_de_aplicaciones"/>Instalación de aplicaciones #

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Con **GECOS Control Center** puede hacerlo de forma remota. Si desea hacerlo localmente, de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando <code>apt-get</code> o <code>gdebi</code>. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Instalacion_Aplicaciones))

# Migración de datos de aplicaciones #

En esta sección se explican los pasos que debe dar para hacer la **migración de datos de aplicaciones** del sistema anterior al nuevo. Esto incluye cuentas de correo electrónico, datos del navegador web (favoritos, proxy, certificados), documentos, accesos directos y fondos de pantalla. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/MigracionDatosAplicaciones))

# Copias de seguridad #

Realizar **copias de seguridad** periódicas es fundamental para disponer de un respaldo de los datos en caso de pérdida. A continuación se dan unas instrucciones básicas para salvaguardar los datos más importantes. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/Copias_Seguridad))

# Actualización del sistema #

Para la **actualización del sistema** a una nueva versión de GECOS deberá seguir estos pasos. ([Seguir leyendo...](https://github.com/gecos-team/gecos-doc/wiki/ActualizacionSistema))

# Solución de problemas #

Durante el uso del sistema se le puede presentar algún problema. A continuación se describen posibles **soluciones a los problemas** más frecuentes:
  * **[Problemas de pantalla](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas de pantalla)**
  * **[Problemas de red](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas de red)**
  * **[Problemas de rendimiento](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas de rendimiento)**
  * **[Problemas de sonido](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Problemas de sonido)**

También le proporcionamos unas nociones de [comandos útiles para diagnóstico](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas#Comandos para diagnóstico). Para problemas no incluidos en este manual puede consultar la ayuda de cada aplicación (disponible generalmente en el **menú Ayuda** o pulsando la tecla **F1**). También puede preguntar en los [foros](http://www.guadalinex.org/participa/foros).

