# Políticas #

# Montaje de unidades externas #

La política **Montaje de unidades externas** permite establecer si un usuario puede o no acceder a **unidades de almacenamiento externas** (pendrives, discos USB, otras particiones del disco, etc). Esta política no afecta al montaje de unidades de almacenamiento en red.

En un puesto GECOS vinculado a un Centro de Control, el usuario no puede montar unidades externas hasta no concederle este permiso.
# Asistente #


<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-usermount.png" width="600" alt="px">
 


# Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [folder_sharing](https://github.com/gecos-team/gecos-doc/wiki/Politicasfolder_sharing)
</WRAP>

|  Parámetro  | Descripción |
| ---- | ---- |
|  **¿Puede montar?**  | Casilla que establece si el usuario puede acceder a unidades de almacenamiento externas. |

# Implicaciones de retirar la política #

Se deja de vigilar si el usuario puede acceder o no a unidades de almacenamiento externas. El usuario queda con la autorización que tenía en el momento de retirar la política.