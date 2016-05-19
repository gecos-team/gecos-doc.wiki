# Políticas #

# Salvapantallas #

La política **Salvapantallas** permite **establecer un salvapantallas**, el retardo y si hay bloqueo con contraseña. 

# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-screensaver.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [desktop_background](https://github.com/gecos-team/gecos-doc/wiki/Politicasdesktop_background)
</WRAP>

|  Parámetro  | Descripción |
| ------ | ------ |
|  **Oscurecer pantalla**  | Casilla para establecer si el salvapantallas aparece tras cierto tiempo de inactividad. |
|  **Retraso de inactividad**  | Tiempo de inactividad (en segundos) que debe transcurrir para que aparezca el salvapantallas. |
|  **Permitir bloqueo de pantalla**  | Casilla para establecer si se bloquea la el salvapantallas con contraseña. |
|  **Tiempo hasta el bloqueo**  | Tiempo (en segundos) que debe transcurrir para bloquear el salvapantallas. |

# Implicaciones de retirar la política #

Se deja de vigilar que el salvapantallas y su configuración sean los indicados en la política.

# Ejemplo #

Rellene los siguientes datos:

  * Oscurecer pantalla: activado
  * Retraso de inactividad: 30
  * Permitir bloqueo de pantalla: activado
  * Tiempo hasta el bloqueo: 20

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Abra una sesión con el usuario al que ha aplicado esta política. No toque el teclado ni el ratón durante 30 segundos y compruebe que el salvapantallas se activa. Si pulsa alguna tecla antes de 20 segundos, el salvapantallas se desactivará, y si pasan esos 20 segundos, el salvapantallas se bloqueará y necesitará la contraseña del usuario para desactivarlo.

Adicionalmente puede comprobar estos valores abriendo un terminal de comandos (con el usuario al que esta aplicando esta política) y tecleando estas órdenes:

Para comprobar que el salvapantallas saltará por inactividad:

<code>gsettings get org.cinnamon.desktop.screensaver idle-activation-enabled</code>

Para ver el tiempo programado para que salte el salvapantallas:

<code>gsettings get org.cinnamon.desktop.session idle-delay</code>

Para comprobar que el salvapantallas se bloqueará por contraseña:

<code>gsettings get org.cinnamon.desktop.screensaver lock-enabled</code>

Para ver el tiempo programado para que el salvapantallas requiera contraseña:

<code>gsettings get org.cinnamon.desktop.screensaver lock-delay</code>
