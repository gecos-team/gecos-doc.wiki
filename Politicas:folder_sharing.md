# Políticas #

# Permisos para compartir #

La política **Permisos para compartir** establece si un usuario puede o no **compartir recursos** en red.

<WRAP center round info 60%>
Esta política no tendrá efecto hasta que el usuario no vuelva a autenticarse. Es decir, si se aplica esta política mientras que un usuario esta autenticado no tendrá efecto hasta el próximo inicio de sesión.
</WRAP>


# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-sharing.png" width="600" alt="px">
  


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [user_mount](https://github.com/gecos-team/gecos-doc/wiki/Politicasuser_mount)
</WRAP>

|  Parámetro  | Descripción |
| -------- | --------- |
|  **¿Puede compartir?**  | Casilla para marcar si el usuario puede compartir recursos en red. |



# Implicaciones de retirar la política #

Se deja de vigilar que el usuario pueda o no compartir recursos en red.

# Ejemplo #

Seleccione un usuario o una unidad organizativa que contenga usuarios. Aplique esta política pero no marque la casilla.

Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y entre con un usuario al que le esté aplicando esta política. Espere a que se actualice. Abra el administrador de archivos, seleccione una carpeta y compruebe que el usuario no puede compartirla.

Adicionalmente puede abrir un terminal de comandos y teclear **id nombredeusuario**. Se le muestran los grupos a los que pertenece el usuario y entre ellos debe estar el grupo **sambashare**


