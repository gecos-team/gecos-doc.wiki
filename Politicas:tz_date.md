# Políticas #

# Administración fecha/hora #

La política **Administración fecha/hora** permite **sincronizar la fecha y hora** con un servidor de tiempo NTP. Es importante que todos los puestos de trabajo tengan la fecha y hora correctas para que las demás acciones se realicen en el momento adecuado.

Durante la instalación del puesto ya configuró un servidor de hora (//ntp server//). Esta política se puede utilizar para cambiar ese servidor. 

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-ntp.png" width="600" alt="px">
  


# Parámetros #

|  Parámetro  | Descripción |
|-----|------|
|  **Servidor NTP**  | La dirección del servidor de tiempo NTP. |

# Implicaciones de retirar la política #

Se deja de vigilar que la fecha y hora estén sincronizadas con un servidor de tiempo NTP.

# Ejemplo #

Escriba el nombre de un servidor de hora accesible desde los puestos, como **ntp.pool.org**

Vaya al puesto de trabajo y espere a que se actualice. Compruebe que el fichero **/etc/default/ntpdate** ahora contiene el nombre del servidor de hora que ha indicado.

Si lo desea puede sincronizar la hora desde el terminal de comandos con la orden:

<code>sudo ntpdate-debian</code>