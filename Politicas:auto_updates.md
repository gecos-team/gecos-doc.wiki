# Políticas #

# Reglas de actualizaciones automáticas #

La política **Reglas de actualizaciones automáticas** configura las **actualizaciones automáticas** del sistema para ciertas fechas o cuando se produzcan ciertas condiciones como inicio del sistema y apagado, inicio de la sesión y apagado, etc.

# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-autoupdates.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [package](https://github.com/gecos-team/gecos-doc/wiki/politicas#Package) y [software_sources](https://github.com/gecos-team/gecos-doc/wiki/politicasSoftware)
</WRAP>
Existen tres opciones para configurar cuándo en el que se harán las actualizaciones. Puede usar solo una de ellas o varias a la vez.

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Mes**  | Número del mes o asterisco (''*'') para todos. |
|  **Día**  | Número del día del mes o asterisco (''*'') para todos. |
|  **Hora**  | Número de la hora (en formato 24 horas) o asterisco (''*'') para todas. |
|  **Minuto**  | Número del minuto o asterisco (''*'') para todos. |

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Actualizar al inicio**  | Establece si se actualiza al arrancar el sistema. |
|  **Actualizar al apagado**  | Establece si se actualiza al apagar el sistema. |

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Día**  | Día de la semana. |
|  **Hora**  | Hora (en formato 24 horas). |
|  **Minuto**  | Minutos. |
# Implicaciones de retirar la política #

Se dejan de ejecutar las actualizaciones automáticas bajo las condiciones indicadas en la política.