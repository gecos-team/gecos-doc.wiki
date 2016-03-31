# Políticas #

# Apagado remoto #

La política **Apagado remoto** ejecuta **un** apagado o reinicio remoto en el puesto de trabajo. La acción se produce a los **5 minutos** de la sincronización del puesto con el Centro de Control (ejecución de chef-client). 

Si la política no se elimina, volverá a ejecutarse el apagado el próximo año en el mismo mes, día, hora y minuto. 

Para ocasionar un nuevo apagado es necesario aplicarla de nuevo:
  * editar, guardar y aplicar los cambios, o
  * quitar la política y volver a ponerla.
# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-remote-shutdown.png" width="600" alt="px">
  


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Tipo de apagado**  | Establece la opción que permite el apagado o el reinicio remoto del equipo. |


# Implicaciones de retirar la política #

Se elimina el apagado o reinicio temporizado del equipo.