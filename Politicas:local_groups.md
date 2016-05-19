# Políticas #

# Grupos locales #

La política **Grupos locales** permite hacer operaciones con **grupos locales** como agregar usuarios. Esta política no crea grupos ni usuarios, ya deben existir de antemano. Si quiere convertir a un usuario en administrador, utilice la política [local_admin_users](https://github.com/gecos-team/gecos-doc/wiki/Politicaslocal_admin_users).

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-groups.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [local_admin_users](https://github.com/gecos-team/gecos-doc/wiki/Politicaslocal_admin_users) y [local_users](https://github.com/gecos-team/gecos-doc/wiki/politicasUsuarios)
</WRAP>

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Usuarios**  | Lista de usuarios que se quiere que pertenezcan al grupo. |
|  **Grupo**  | Nombre del grupo. |


Puede añadir tantos como desee.
# Implicaciones de retirar la política #

Se deja de vigilar que los usuarios indicados formen parte del grupo en cuestión.

# Ejemplo #

Pulse **+** e introduzca los siguientes datos: 
 
  * Usuarios: usuariotest
  * Grupo: lpadmin

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Compruebe que el usuario **usuariotest** puede administrar impresoras. O bien abra una terminal de comandos y teclee **id usuariotest**. Compruebe que en la lista de grupos que se muestra está el grupo **lpadmin**.

