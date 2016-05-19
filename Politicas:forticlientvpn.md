# Políticas #

# VPN de FortiClient #

La política **VPN de FortiClient** permite **configurar una conexión VPN**.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-vpn.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [cert](https://github.com/gecos-team/gecos-doc/wiki/Politicascert) y [web_browser](https://github.com/gecos-team/gecos-doc/wiki/Politicasweb_browser)
</WRAP>

Conexiones

|  Parámetro  | Descripción |
| ------ | ------ |
|  Nombre  | Nombre que asignamos a nuestra configuración de VPN. |
|  Servidor  | Servidor VPN. |
|  Puerto  | Puerto de nuestra conexión VPN. |

|  Parámetro  | Descripción |
| ------ | ------ |
|  Servidor Proxy  | Dirección de nuestro Servidor Proxy. |
|  Puerto del Proxy  | Puerto de nuestro servidor Proxy. |
|  Usuario del Proxy  | Usuario de nuestro servidor Proxy. |
|  Arranque automático  | Activación automatica de nuestro servidor VPN. |
|  Frecuencia del keepalive  | Intervalo para comprobar el estado del servidor. |

# Implicaciones de retirar la política #

Se deja de vigilar que la conexión VPN este configurada tal y como se indica en la política.
