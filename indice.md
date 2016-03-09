# Manual técnico de GECOS #

Con este **manual técnico de GECOS** aprenderá a instalar y configurar los puestos de trabajo GECOS.

# ¿Qué es GECOS? #
{{ :logo-gecos-v2b.png?200|}}
**GECOS** (acrónimo de **G**uadalinex **E**scritorio **CO**rporativo e**S**tándar) es una **infraestructura microinformática corporativa basada en software libre**. Se compone de un **sistema operativo** y un numeroso catálogo de aplicaciones -con licencia libre- para el puesto de trabajo, más un servidor capaz de controlar estos puestos remotamente desde una interfaz web centralizada llamada [GECOS Centro de Control](https://github.com/gecos-team/gecos-doc/wiki/:gecoscc:indice).
# Requisitos #

Existen **dos versiones de GECOS** disponibles, una **ligera** o **Lite** para equipos con prestaciones reducidas y una **completa** o **Integral** para equipos más potentes. La diferencia entre ambas es el entorno de escritorio utilizado (LXDE para la versión Lite y Cinnamon para la Integral) y el número de aplicaciones que vienen instaladas de serie. No obstante, con posterioridad podrá [instalar o desinstalar las aplicaciones](#instalación_de_aplicaciones) que desee.

|                   ^  Versión Lite  ^^  Versión Integral  ^^
|                   ^  Requisitos mínimos  ^  Requisitos recomendados  ^  Requisitos mínimos  ^  Requisitos recomendados  ^
^  Procesador       |  Intel/AMD con 1 núcleo  |  Intel/AMD con 1 núcleo  |  Intel/AMD con 1 núcleo  |  Intel/AMD con 2 núcleos  |
^  Memoria RAM      |  256 MB  |  512 MB  |  512 MB  |  1 GB  |
^  Disco duro       |  2 GB  |  5 GB  |  3 GB  |  5 GB  |
^  Tarjeta gráfica  |  SVGA  |  SVGA ATI, Nvidia o Intel  |  Con aceleración 3D y 32 MB\\ Nvidia, AMD/ATI, Intel\\ (Modelos del 2006 en adelante)  |  Con aceleración 3D y 256 MB\\ Nvidia, AMD/ATI, Intel\\ (Modelos del 2008 en adelante)  |

# ¿Cómo conseguir GECOS? #

<WRAP right round download 30%>
[[http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso|Descargar GECOS v2]]
</WRAP>

**GECOS se encuentra disponible gratuitamente para ser descargado.** En la [[http://www.guadalinex.org/descargador/index.php?nombre=GECOS-v2-32B-latest.iso|dirección de descarga]] encontrará los archivos necesarios para la instalación.

El más importante es el fichero **.iso** que contiene el sistema operativo y las aplicaciones. Se puede [[:grabar en un soporte#opcion_1grabacion_en_un_dvd|grabar en un DVD]] o en una [[:grabar en un soporte#opcion_2grabacion_en_una_memoria_usb|memoria USB]] y puede instalarlo en tantos ordenadores como desee.

Con la suma de verificación **MD5SUM** podrá comprobar que la descarga ha sido correcta.

# Comprobación de la suma de verificación #

Antes de grabar el fichero **.iso** descargado, es recomendable **comprobar que la suma de verificación** (o //hash// [[wp>es:MD5|MD5]]) coincide con la proporcionada en la página de descarga. Esto sirve para verificar que el archivo se ha bajado correctamente.

Si se encuentra en Windows, puede utilizar el programa [[http://sourceforge.net/projects/md5summer/|MD5summer]] ([[http://sourceforge.net/projects/md5summer/files/md5summer/md5summer%20v1.2.0.05/md5v12005.zip/download|enlace directo]]). Este software no requiere instalación, simplemente descárguelo y ejecútelo. Con el menú del programa, busque el directorio donde se encuentra el fichero **.iso**, elija «Create sums», seleccione el fichero con el botón «Add» y haga clic en «OK». El //hash// aparecerá en unos segundos y podrá verificar si coincide con el proporcionado.

Si se encuentra en GNU/Linux, desde la consola vaya al directorio donde tenga el fichero **.iso** y ejecute el siguiente comando: **md5sum nombre-del-fichero.iso**. Compruebe que el //hash// que se muestra coincide con el proporcionado.

En caso de que la suma de verificación no coincida, deberá volver a bajar el fichero **.iso** ya que probablemente hubo un error en la descarga.

# Grabación en un DVD o memoria USB #

**Antes de [[#probar_gecos_sin_instalarlo|probar]] o [[#instalacion_de_gecos|instalar GECOS]]** en su equipo, necesita **grabar** en un [[:grabar_en_un_soporte#opcion_1grabacion_en_un_dvd|DVD]] o [[:grabar_en_un_soporte#opcion_2grabacion_en_una_memoria_usb|memoria USB]] el fichero **.iso** que ha descargado. No sirve arrastrar directamente el fichero al dispositivo, debe grabarlo de un modo especial. ([[:Grabar en un soporte|Seguir leyendo...]])

# Probar GECOS sin instalarlo #
{{ :gecos-tec:probar-gecos-lite1.png?250|Puede escoger entre probar o instalar GECOS}}
Puede **probar GECOS** en su equipo **sin necesidad de instalarlo** y **sin riesgo** alguno. Esto puede servirle para comprobar que GECOS es compatible con su ordenador o simplemente para descubrir cómo es el sistema operativo. ([[:gecos-tec:Probar|Seguir leyendo...]])

# Instalación de GECOS #

La **instalación de GECOS** es sencilla, un asistente le guiará a través de todo el proceso. Se le pedirá que indique el idioma, en que zona del disco duro se instalará, franja horaria, distribución de teclado y otras opciones. ([[:gecos-tec:Instalar|Seguir leyendo...]])

# Primer arranque y configuración #
{{ :gecos-tec:firstboot-network.png?250|Asistente de Configuración de GECOS}}
Cuando haya instalado GECOS en el puesto de trabajo y reinicie por primera vez, se mostrará automáticamente el **Asistente de Configuración de GECOS**. Este asistente le ayudará a incluir el equipo nuevo en la red de su organización, vinculándolo a un servidor de credenciales (LDAP o Directorio Activo) y/o a un servidor GECOS. ([[:gecos-tec:FirstBoot|Seguir leyendo...]])

# Instalación de aplicaciones # {#instalación_de_aplicaciones}

La **instalación de aplicaciones** es sencilla y puede realizarse de varias maneras. Con **GECOS Control Center** puede hacerlo de forma remota. Si desea hacerlo localmente, de forma visual puede usar **Synaptic** o **gdebi-gtk**, mientras que si prefiere la **consola** puede emplear el comando **apt-get** o **gdebi**. ([[:Instalar aplicaciones gecos|Seguir leyendo...]])

# Migración de datos de aplicaciones #

En esta sección se explican los pasos que debe dar para hacer la **migración de datos de aplicaciones** del sistema anterior al nuevo. Esto incluye cuentas de correo electrónico, datos del navegador web (favoritos, proxy, certificados), documentos, accesos directos y fondos de pantalla. ([[:Migración|Seguir leyendo...]])

# Copias de seguridad #

Realizar **copias de seguridad** periódicas es fundamental para disponer de un respaldo de los datos en caso de pérdida. A continuación se dan unas instrucciones básicas para salvaguardar los datos más importantes. ([[:gecos-tec:Backup|Seguir leyendo...]])

# Actualización del sistema #

Para la **actualización del sistema** a una nueva versión de GECOS deberá seguir estos pasos. ([[:gecos-tec:Actualizar|Seguir leyendo...]])

# Solución de problemas #

Durante el uso del sistema se le puede presentar algún problema. A continuación se describen posibles **soluciones a los problemas** más frecuentes:
  ' **[[:solucion de problemas#Problemas de pantalla|Problemas de pantalla]]**
  ' **[[:solucion de problemas#Problemas de red|Problemas de red]]**
  ' **[[:solucion de problemas#Problemas de rendimiento|Problemas de rendimiento]]**
  ' **[[:solucion de problemas#Problemas de sonido|Problemas de sonido]]**

También le proporcionamos unas nociones de [[:solucion de problemas#Comandos para diagnóstico|comandos útiles para diagnóstico]]. Para problemas no incluidos en este manual puede consultar la ayuda de cada aplicación (disponible generalmente en el **menú Ayuda** o pulsando la tecla **F1**). También puede preguntar en los [[http://www.guadalinex.org/participa/foros|foros]].

