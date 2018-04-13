# Políticas #

# Bloqueo del menú de arranque #

La política **Bloqueo del menú de arranque** se utiliza para impedir que un usuario de un puesto de trabajo detenga el arranque normal de su ordenador y modifique las opciones de inicio antes de continuar con el arranque.

La instalación inicial de un puesto GECOS agrega automáticamente un gestor de arranque (GRUB2) para permitir la convivencia con otros sistemas operativos. Por defecto este menú puede ser controlado por el usuario, y es recomendable bloquearlo con clave.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-power.png" width="600" alt="px">
  


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **¿Bloquear el menú de inicio?**  | Marcar para que el menú de arranque quede bloqueado y no pueda modificarse sin el usuario/clave que se indica a continuación |
|  **Usuario de desbloqueo**  | Un nombre de usuario (no está relacionado con usuarios del puesto o del directorio |
|  **Clave de desbloqueo**  | Contraseña |


# Implicaciones de retirar la política #

Se deja de vigilar el menú de arranque, por lo que puede cambiarse manualmente si se dispone de permisos.

# Ejemplo #

Fije el **CPU frequency governor** a **powersave**

Rellene los datos:

  * Hora: 12
  * Minuto: 00


Pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice. Abra un terminal de comandos y teclee **cpufreq-info**. Compruebe que ahora la política de consumo de energía de la CPU (**current policy**) ha cambiado a **powersave**.

Compruebe que a las 12:00 el equipo se apaga automáticamente.
