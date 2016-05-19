# Políticas #

# Lanzador de scripts #

La política **Lanzador de scripts** establece el **lanzamiento de scripts** durante el arranque o apagado del sistema.

El script o comando debe existir en el puesto y ser ejecutable (debe estar en una ruta de búsqueda de ejecutables)

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-scriptslauncher.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas:  [user_apps_autostart](https://github.com/gecos-team/gecos-doc/wiki/user_apps_autostart)
</WRAP>

|  Parámetro  | Descripción  |
| ----------- | -----------  |
|  **Script para ejecutar al inicio**  | Scripts a lanzar durante el arranque del sistema. |
|  **Script para ejecutar al apagado**  | Scripts a lanzar durante el apagado del sistema. |

Puede incluir todos los que desee.
# Implicaciones de retirar la política #

Se retira el lanzamiento de los scripts indicados

# Ejemplo #

Cree en el directorio **/usr/local/bin** del puesto un script sencillo (**gecos-user-log.sh**)que guarde en un fichero la hora en se ejecuta:

<WRAP center round box 60%>
#!/bin/sh

date > > /var/log/user.log
</WRAP>

Cambie los permisos para que sea ejecutable y pruébelo una vez, lanzándolo manualmente.

Vuelva al Centro de Control. Pulse **+** y escriba gecos-user-log.sh. 

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y reinicielo. Haga login para verificar que en el archivo **/var/log/user.log** se ha grabado la fecha y hora en que arrancó el equipo.

<WRAP center round tip 60%>
En un entorno real, el script estaría empaquetado en el repositorio o se descargaría desde una url usando la política de copia de ficheros.
</WRAP>
