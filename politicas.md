# Políticas #

# <a name="package"/>Administración de paquetes #

La política **Administración de paquetes** permite instalar o desinstalar **paquetes** de software. Puede controlar el catálogo de aplicaciones disponible con la política [software_sources](https://github.com/gecos-team/gecos-doc/wiki/politicasSoftware#software_sources).

# <a name="asistente"/>Asistente #

|  {{ :gecoscc:politicas:gecoscc-package.png?600px}}  |
| ------------ | ------------ |

# <a name="parametros"/>Parámetros #
<WRAP right round info 30%>
Políticas relacionadas: [app_config](https://github.com/gecos-team/gecos-doc/wiki/politicasConfiguracion), [auto_updates](https://github.com/gecos-team/gecos-doc/wiki/politicasReglas) y [software_sources](https://github.com/gecos-team/gecos-doc/wiki/politicasSoftware#software_sources)
</WRAP>

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Lista de paquetes para instalar**  | Lista de los nombres de paquetes a instalar. |
|  **Lista de paquetes para eliminar**  | Lista de los nombres de paquetes a desinstalar. |

# <a name="implicaciones"/>Implicaciones de retirar la política #

Se deja de vigilar que los paquetes indicados en la política estén instalados o desinstalados.
