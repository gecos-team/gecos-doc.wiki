# Autoconfiguración #

Para simplificar el [primer arranque y configuración](https://github.com/gecos-team/gecos-doc/wiki/firstboot) tras la instalación de GECOS en los puestos de trabajo, en GECOS Centro de Control dispone de un editor de **autoconfiguración** que permite almacenar parámetros comunes para descargarlos en los puestos de trabajo a través de la red. Este **editor de parámetros** se encuentra en el menú superior, perfil de usuario, opción «**Establecer variables**».


<img src="/gecos-team/gecos-doc/wiki/images/gecos-tec/firstboot-auto.png" width="300" alt=" Pantalla de descarga de la autoconfiguración, en el Asistente de Configuración de GECOS.">
 



Basta rellenar esta pantalla una sola vez y guardar los datos en el servidor GECOS. Cuando configure por primera vez un puesto de trabajo, sólo tiene que proporcionar en la pantalla de «[Autoconfiguración](https://github.com/gecos-team/gecos-doc/wiki/firstboot#Autoconfiguracion)» la siguiente URL: ''http://GECOS-SERVER/auth/config/''. Por seguridad, le pedirá el usuario y contraseña de administrador de GECOS Centro de Control para poder bajarse la autoconfiguración.

# Parámetros generales #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **URI ntp**  | Dirección del servidor de tiempo NTP para sincronización de fecha y hora.  |
|  **Tipo de autenticación**  | Modo de identificación de usuarios, puede ser LDAP o Directorio Activo. |

# LDAP #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/autoconfig.png" width="400" alt="Editor de autoconfiguración, con LDAP.">


|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **uri**  | Dirección para el LDAP. |
|  **base**  | Base de búsquedas para usuarios. |
|  **base group**  | Base de búsquedas para grupos. |
|  **binddn**  | DN de conexión. |
|  **bindpwd**  | Clave para conexión. |

# Directorio Activo #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/autoconfig2.png" width="400" alt="Editor de autoconfiguración, con Directorio Activo.">


|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **FQDN**  | Nombre de dominio completamente cualificado. |
|  **WORKGROUP**  | Grupo de trabajo. |

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **SSSD conf**  | Fichero de configuración para SSSD. |
|  **KRB5 conf**  | Fichero de configuración para Kerberos. |
|  **SMB conf**  | Fichero de configuración para Samba. |
|  **PAM conf**  | Fichero de configuración para PAM. |


