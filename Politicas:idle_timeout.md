# Políticas #

# Control de inactividad de sesión #

La política **Control de inactividad de sesión** se utiliza para configurar el tiempo máximo de inactividad de un usuario y la ejecución de un comando de Linux cuando expire el tiempo de inactividad.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-idle-timeout.png" width="600" alt="px">
  


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **¿Control de inactividad habilitado?**  | Sólo si se marca esta casilla habrá control de inactividad en el puesto |
|  **Tiempo de inactividad**  | Número de minutos de inactividad que provocarán la ejecución del comando. |
|  **Comando**  | Comando de Linux a ejecutar cuando se detecta que el usuario no está activo. |
|  **Notificacion**  | Permite especificar un texto para notificar al usuario que han pasado X minutos de inactividad  |


# Implicaciones de retirar la política #

Se deja de vigilar la configuración del control de inactividad del quiosco.

# Ejemplo #

Marque la casilla *¿Control de inactividad habilitado?*, ponga 10 minutos en *Tiempo de inactividad*, escriba el comando "killall firefox" y pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice.

Reinicie el puesto de trabajo y a partir de ese momento tras 10 minutos de inactividad se cerrará el navegador Firefox.

