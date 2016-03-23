# Actualización del sistema #

La **actualización del sistema** puede hacer referencia a dos cosas. Primero, a pequeñas actualizaciones de los paquetes instalados en el sistema. Segundo, a una actualización completa cuando salga una nueva versión del sistema.

# Antes de actualizar #

Es recomendable hacer una copia de los datos y las cuentas de usuarios **antes de actualizar** el sistema, por si surgieran problemas durante el proceso, sobre todo si se trata de una actualización con grandes cambios. Para aprender dónde se encuentran estos datos y como salvaguardarlos, vea la sección de «[Copia de seguridad](https://github.com/gecos-team/gecos-doc/wiki/Copias_Seguridad)».

# Actualización sin cambio de versión #

Para realizar una **actualización sin cambio de versión**  debe utilizar el comando <code>sudo apt-get upgrade</code>. Antes es conveniente actualizar la lista de paquetes disponibles con <code>sudo apt-get update</code>.

Esta opción solo actualiza los paquetes cuyas dependencias no requieran instalar o desinstalar otros paquetes.

|  <img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/actualizar1.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/actualizar2.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/actualizar3.png" width="280">  |
| ------------ |------------ |------------ |
|  Paso 1: Actualice la lista de paquetes con <code>sudo apt-get update</code>.  |  Paso 2: La lista de paquetes queda actualizada.  |  Paso 3: Actualice los paquetes instalados con <code>sudo apt-get upgrade</code>. Este paso requiere confirmación.  |

# Actualización a una versión superior #

Para realizar una **actualización a una versión superior** debe utilizar el comando <code>sudo apt-get dist-upgrade</code>. Antes es conveniente actualizar la lista de paquetes disponibles con <code>sudo apt-get update</code>.

Esta opción puede instalar o desinstalar paquetes que sean dependencias de otros.

|  <img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/actualizar1.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/actualizar2.png" width="280">  |  <img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/actualizar4.png" width="280">  |
|------------ |------------ |------------ |
|  Paso 1: Actualice la lista de paquetes con <code>sudo apt-get update</code>.  |  Paso 2: La lista de paquetes queda actualizada.  |  Paso 3: Actualice el sistema completo con <code>sudo apt-get dist-upgrade</code>. Este paso requiere confirmación.  |

# Solución de problemas #

Si tras la actualización hay algo que se ha desconfigurado o no funciona del todo bien, por ejemplo la pantalla, la red, el rendimiento o el sonido, consulte la sección «[Solución de problemas](https://github.com/gecos-team/gecos-doc/wiki/Soluci%C3%B3nProblemas)». También contiene una lista de comandos que pueden serle útiles para diagnóstico de problemas.
