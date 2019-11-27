# Políticas #

# Gestor de inicio de sesión #

La política **Gestor de inicio de sesión** se utiliza para configurar el gestor de inicio de sesión en la distribución de GECOS para quioscos.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-dm.png" width="600" alt="px">
  


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **Display Manager**  | Puede ser [MDM](https://github.com/linuxmint/mdm) o [LightDM](https://es.wikipedia.org/wiki/LightDM) |
|  **Login automático**  | Marcando la casilla se habilita el inicio de sesión automático |



# Implicaciones de retirar la política #

Se deja de vigilar qué gestor de inicio de sesión se utiliza y si se hace o no login automático.

# Ejemplo #

Seleccione LightDM como *Display Manager*, pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice.

Reinicie el equipo y deberá ver que el gestor de inicio de sesión ha cambiado y ahora es LightDM.

