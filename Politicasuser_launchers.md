# Políticas #

# User_Launchers #

La política **User_Launchers** permite establecer **lanzadores de aplicaciones** en el escritorio.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-userlaunchers.png" width="600" alt="px">
 


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [desktop_control](https://github.com/gecos-team/gecos-doc/wiki/Politicasdesktop_control) y [desktop_menu](https://github.com/gecos-team/gecos-doc/wiki/Politicasdesktop_menu)
</WRAP>

|  Parámetro  | Descripción |
| ---- | ---- |
|  **Acceso directo**  | Nombres de los ficheros de tipo ''.desktop'' (incluyendo dicha extensión) de las aplicaciones a colocar en el escritorio. |

Puede añadir tantos como desee.
# Implicaciones de retirar la política #

Se deja de vigilar que los lanzadores indicados en la política estén en el escritorio pero no se eliminan.

# Posibles errores contemplados #

Si obtenemos un error en el cual nos indica lo siguiente ''2014/12/12 12:12:12: Is a directory - /home/usuario/Escritorio/'' es debido a que el usuario no se ha entrado nunca en el equipo, es necesario que éste entre por primera vez en el equipo para que genere el Escritorio