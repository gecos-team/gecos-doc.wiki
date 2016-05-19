# Políticas #

# Usuarios #

Los **Usuarios** gestionados por esta política son aquellos cuyas credenciales se comprueban en el propio puesto de trabajo, sin consultar sistemas de directorio externos (como LDAP o Active Directory). 

La política **Usuarios** permite hacer operaciones con **usuarios locales** del puesto, como crear, modificar o eliminar usuarios.

Como esta política permite al administrador ver o cambiar la contraseña del usuario local, no debe emplearse más que para crear usuarios con bajos requerimientos de seguridad.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-localusers.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [local_admin_users](https://github.com/gecos-team/gecos-doc/wiki/Politicaslocal_admin_users) y [local_groups](https://github.com/gecos-team/gecos-doc/wiki/Politicaslocal_groups)
</WRAP>

|  Parámetro  | Descripción |
| ---------| ----------- | 
|  **Acción**  | La acción a realizar sobre el usuario: crear, modificar o eliminar. |
|  **Usuario**  | El nombre del usuario. |
|  **Contraseña**  | La contraseña del usuario. |
|  **Nombre Completo**  | La contraseña del usuario. |
|  **Grupos**  | Los grupos a los que debe pertenecer. |

# Implicaciones de retirar la política #

Se deja de vigilar que los usuarios indicados en la política estén creados, modificados o eliminados, según el caso.

# Ejemplo #

Pulse **+** e introduzca los siguientes datos: 

  * Acción: create
  * Usuario: usuariotest
  * Contraseña: $1$0tc9MAtN$xy8gXurMYIelfLVlq162N.
  * Nombre Completo: Usuario de prueba 
  * Grupo: usuariotest

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Compruebe que puede hacer login con el usuario **usuariotest** y la clave **1234**. 
