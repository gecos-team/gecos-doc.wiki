##  Políticas
###  Control Remoto

La política **Control remoto** permite la asistencia técnica "online" por un experto para solucionar algún problema que se le presente al usuario.

### Asistente

![remote-control](/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-remote-control.png)


### Parámetros

|  Parámetro  | Descripción |
| ----- | ------ |
|  **Habilitar HelpChannel**  | Si marca esta casilla, habilitará el soporte técnico "online". Se instalará el software en el puesto que permite el control remoto (el usuario debe ejecutarlo desde el menú)|
|  **Habilitar SSH**  | Si marca esta casilla, habilitará el servicio SSH para conexión remota. |
|  **URL de túnel**  | URL que apunta al servicio de HelpChannel. En general debe estar vacío.|
|  **Verificación SSL**  | Si marca esta casilla habilitará la verificación de certificado SSL. Normalmente debe estar marcada.|


### Implicaciones de retirar la política

Se desinstala el software de control remoto y sus configuraciones, imposibilitando que el puesto pueda ser atendido remótamente.