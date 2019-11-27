# Políticas #

# Modo diagnóstico #

La política **Modo diagnóstico** se utiliza para poner el puesto en un modo especial que hace que suba los logs de ejecución de agente de GECOS al Centro de Control para su consulta.

El modo diagnóstico se activa durante 24 horas. Al cabo de ese plazo se desactiva automáticamente.

# Asistente #

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-debug-mode.png" width="600" alt="px">
  


# Parámetros #

|  Parámetro  | Descripción |
| ------------ | ------------ |
|  **¿Habilitar el modo diagnóstico para este puesto?**  | Marcando esta casilla se habilita el modo diagnóstico) |




# Implicaciones de retirar la política #

El puesto abandona el modo diagnóstico y por lo tanto deja de enviar logs al Centro de Control.

# Ejemplo #

Marque la casilla *¿Habilitar el modo diagnóstico para este puesto?*, pulse **Guardar**. Encole los cambios.

Vaya al puesto de trabajo y espere a que se actualice.

A partir de ese momento cada vez que se ejecute el agente se subirán los logs pertientes al Centro de Control GECOS donde podrán ser consultados.

<img src="/gecos-team/gecos-doc/wiki/images/gecoscc/politicas/gecoscc-debug-mode-cc.png" width="600" alt="px">
