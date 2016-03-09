# Copias de seguridad #

Realizar **copias de seguridad** periódicas es fundamental para disponer de un respaldo de los datos en caso de pérdida. A continuación se dan unas instrucciones básicas para salvaguardar los datos más importantes. Adáptelas a sus necesidades concretas.

<WRAP center round tip 90%>
Las copias de seguridad que realice se deberían guardar en un dispositivo de almacenamiento distinto del original, ya que si el original es dañado, la copia de seguridad también podría resultar afectada.
</WRAP>

# Datos #

Los **datos** de cada usuario se almacenan normalmente en su directorio <code>/home/</code>, cuya ruta es <code>/home/nombredeusuario/</code>. Puede crear una copia individual para cada usuario o conjunta, la orden sería:

  * **Individualmente:**
    * <code>sudo tar -czf /var/backups/home-juan.tar.gz /home/juan/</code>
    * <code>sudo tar -czf /var/backups/home-pedro.tar.gz /home/pedro/</code>
    * Y así sucesivamente...
  * **Conjuntamente:** <code>sudo tar -czf /var/backups/home-todos.tar.gz /home/</code>

# Usuarios #

Los datos de las cuentas de **usuarios** se encuentran en distintos ficheros. A continuación se enumeran y se explica qué contienen:

  * <code>/etc/passwd</code>: información sobre las cuentas de usuario.
  * <code>/etc/shadow</code>: las contraseñas cifradas de usuarios y otros datos.
  * <code>/etc/group</code>: información sobre los grupos a los que pertenecen los usuarios.
  * <code>/etc/gshadow</code>: las contraseñas cifradas de grupos y otros datos.

  * <code>/var/spool/mail</code>: opcionalmente puede también querer copiar los correos del sistema.
# Programación de tareas con cron #

Puede **programar** la creación de las **copias de seguridad** con **cron**. Para ello debe incluir su nueva tarea abriendo el editor de cron del siguiente modo: <code>crontab -e</code>. Si es la primera vez que entra en cron, le pedirá que escoja un editor de textos.

Una vez dentro, deberá programar la tarea propiamente dicha. Cada línea del fichero es una tarea, vaya al final e incluya una nueva línea con el formato <code>m h   dom mon dow   command</code>. Donde cada campo significa:
  * <code>m</code>: minutos (minutes)
  * <code>h</code>: horas (hours)
  * <code>dom</code>: día del mes (day of month)
  * <code>mon</code>: mes (month)
  * <code>dow</code>: día de la semana (day of week)
  * <code>command</code>: comando a ejecutar

Por ejemplo, si quiere hacer una copia de seguridad de todo el directorio <code>/home/</code> todos los días a las 00:00, escriba lo siguiente:

  * <code>0 0   * * *   tar -czf /var/backups/home-todos.tar.gz /home/</code>

Si quiere incluir la fecha en el nombre del fichero, hágalo del siguiente modo:

  * <code>0 0   * * *   tar -czf /var/backups/home-todos-$(date +\%Y\%m\%d).tar.gz /home/</code>

Para ver todas las tareas programadas sin tener que entrar al editor, utilice el comando <code>crontab -l</code>.