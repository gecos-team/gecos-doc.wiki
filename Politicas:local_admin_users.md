# Políticas #

# Administradores locales #

La política **Administradores locales** concede o revoca **privilegios de administrador** a los usuarios indicados. 

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/local_admin_users.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [local_groups](https://github.com/gecos-team/gecos-doc/wiki/Politicaslocal_groups) y [local_users](https://github.com/gecos-team/gecos-doc/wiki/Politicaslocal_users)
</WRAP>

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Usuarios**  | Lista de usuarios a los que asignarles permisos de administrador. |
|  **Usuarios a eliminar**  | Lista de usuarios a los que retirar permisos de administrador. |


# Implicaciones de retirar la política #

Se deja de vigilar que los usuarios indicados tengan privilegios de administrador. Para eliminar los permisos de administración debe hacerse explícitamente usando la segunda lista, "Usuarios a eliminar".

# Ejemplo #

Pulse **+** e introduzca el identificador de un usuario que pueda hacer login en el puesto: **usuariotest**. Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Haga login con ese usuario. Compruebe que puede realizar alguna acción que requiera permisos de administrador, como instalar paquetes de software con **Synaptic**.
