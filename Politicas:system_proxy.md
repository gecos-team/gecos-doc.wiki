# Políticas #

# Configuración de Proxy #

La política **Configuración de Proxy** se utiliza para configurar el proxy para la conexión a internet en la red de una organización.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-system-proxy.png" width="600" alt="px">
  


# Parámetros #

## Configuración General del Proxy ##

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Proxy HTTP**  | URI o IP del proxy HTTP |
|  **Puerto del Proxy HTTP**  | Si se deja en blanco se usa el puerto 80 |
|  **Proxy HTTPS**  | URI o IP del proxy HTTP |
|  **Puerto del Proxy HTTPS**  | Si se deja en blanco se usa el puerto 443 |
|  **Url de Autoconfiguración del Proxy** | Puede dejarse en blanco |
|  **¿Desactivar proxy?** | Si se marca esta casilla se desactiva el uso del proxy |


## Configuración del Proxy en Mozilla (Firefox/Thunderbird) ##

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Forma de Configurarlo** | NO_PROXY, AUTODETECT, SYSTEM, MANUAL, AUTOMATIC |
|  **Proxy HTTP**  | URI o IP del proxy HTTP |
|  **Puerto del Proxy HTTP**  | Si se deja en blanco se usa el puerto 80 |
|  **Proxy HTTPS**  | URI o IP del proxy HTTP |
|  **Puerto del Proxy HTTPS**  | Si se deja en blanco se usa el puerto 443 |
|  **Url de Autoconfiguración del Proxy** | Puede dejarse en blanco |
|  **No usar proxy para** | Relación de IPs o dominos para los que no se desea usar el proxy (http://kb.mozillazine.org/Network.proxy.no_proxies_on) |

### Formas de configuración de Proxy en Mozilla ###
* **NO_PROXY:** Conexión a internet sin proxy.
* **AUTODETECT:** Autodetectar la configuración del proxy.
* **SYSTEM:** Usar el proxy configurado a nivel de sistema.
* **MANUAL:** Usar la configuración especificada en los campos *Proxy HTTP* y *Puerto del Proxy HTTPS* para configurar el proxy.
* **AUTOMATIC:** Configurar el proxy mediante la *Url de Autoconfiguración del Proxy*.


# Implicaciones de retirar la política #

Se deja de vigilar la configuración del proxy.

# Ejemplo #

Despliegue el grupo *Configuración del Proxy en Mozilla (Firefox/Thunderbird)*, seleccione la opción *MANUAL*, escriba la IP de su proxy en los campos *Proxy HTTP* y *Proxy HTTPS*, pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice.

Reinicie el equipo y deberá ver que la configuración del Firefox ha cambiado y la conexión a internet se realiza a través del proxy especificado.

