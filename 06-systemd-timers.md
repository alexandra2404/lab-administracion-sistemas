# 6. Tareas programadas con systemd timers

En la práctica, TechCorp quería dejar de usar cron para las tareas de mantenimiento y pasarlas a systemd. Así tienen los logs en el journal, pueden poner dependencias y recuperan las tareas que no se ejecutaron porque el servidor estaba apagado.

## Entorno

- Ubuntu Server 24.04 LTS en VirtualBox (`srv-lnx-cv`), la misma máquina de la práctica de cron.

Monté dos tareas.

La primera es una copia de seguridad diaria (`manteniment-cv`). Es un servicio `oneshot` que se ejecuta con un usuario sin privilegios (`svc-backup`) y lo lanza un timer a las 2:30. Con `Persistent=true`, si el servidor estaba apagado a esa hora, la copia se hace al arrancar.

La segunda es un script de salud (`health-cv`) que apunta en el journal la carga, la memoria libre y el disco. Se ejecuta 2 minutos después de arrancar y luego cada 10 minutos.

![Los timers activos, con la próxima y la última ejecución](capturas/03-list-timers.png)
*Los timers activos, con la próxima y la última ejecución*

## Condiciones y avisos

Con `ConditionPathExists=/srv/dades`, si no existe la carpeta de datos la tarea se salta, pero no cuenta como fallo.

Para cuando sí falla, hice una plantilla `avis-fallada@.service` que escribe un aviso crítico en el journal, y la enganché con `OnFailure=`. La probé forzando un fallo con `exit 1` y otro por timeout, y en los dos casos salió el aviso.

![El servicio falla a propósito y salta la alerta de OnFailure](capturas/03-alerta-onfailure.png)
*El servicio falla a propósito y salta la alerta de OnFailure*

## Limitar el servicio

Con `systemd-analyze security` se ve lo expuesto que está un servicio. Le añadí esto a la copia:

- `NoNewPrivileges=true`: el script no puede ganar más privilegios.
- `ProtectSystem=strict` y `ReadWritePaths=`: todo en solo lectura menos las carpetas de copias y logs.
- `ProtectHome=true` y `PrivateTmp=true`: no ve `/home` y tiene su propio `/tmp`.
- `CPUQuota=50%`, `MemoryMax=256M`, `Nice=15` e `IOSchedulingClass=idle`: para que la copia no se coma el servidor.

La puntuación bajó de 9.2 (UNSAFE) a 8.3 (EXPOSED). Mejoró, aunque todavía se podría restringir más.

Para terminar, practiqué a filtrar el journal por unidad, por fecha, por prioridad y por etiqueta, a sacar los eventos en JSON y a dejar el journal persistente entre reinicios.

![Copia ejecutada por el timer y nivel de exposición con systemd-analyze security](capturas/03-systemd-analyze-security.png)
*Copia ejecutada por el timer y nivel de exposición con systemd-analyze security*
