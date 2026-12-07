# 5. Gestión de servicios con systemd y un servicio propio

## Entorno

- El mismo Ubuntu Server 24.04 LTS de la práctica de Samba (`dc1-cvr`), en VirtualBox.

## Control de servicios

Con `rsyslog` como ejemplo practiqué el ciclo completo: `status`, `is-active`, `start`, `stop`, `restart`, `reload`, `enable` / `disable` y, sobre todo, `mask` / `unmask`. Un servicio enmascarado apunta a `/dev/null` y no se puede arrancar ni a mano ni como dependencia de otro, lo cual es útil para asegurarse de que algo no se levanta.

## Servicio propio: techcorp-monitor

Escribí un script en `/usr/local/bin/mon_techcorp.sh` que cada 15 segundos apunta la hora y el estado de la memoria en `/var/log/mon_techcorp.log`, y lo convertí en un servicio:

```ini
# /etc/systemd/system/techcorp-monitor.service
[Unit]
Description=Servicio de monitorización de memoria para Techcorp
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/mon_techcorp.sh
User=nobody
Restart=always

[Install]
WantedBy=multi-user.target
```

El servicio corre como `nobody` y el log tiene como propietario `nobody:nogroup`, para que pueda escribir en él sin necesitar root.

```bash
sudo systemd-analyze verify techcorp-monitor.service
sudo systemctl daemon-reload
sudo systemctl enable --now techcorp-monitor
```

## Prueba de recuperación

Maté el proceso con `kill -9 <PID>` y con `systemctl status` se ve cómo systemd detecta la caída y lo vuelve a arrancar con otro PID, gracias a `Restart=always`. Después revisé lo ocurrido en el journal:

```bash
journalctl -u techcorp-monitor.service
journalctl -f -u techcorp-monitor.service --since "15 min ago"
```

![Después del kill -9, systemd vuelve a arrancar el servicio](capturas/06-reinicio-automatico.png)
*Después del kill -9, systemd vuelve a arrancar el servicio*

## Preguntas de la práctica

**¿Qué riesgo tiene definir un servicio con `User=root` en lugar de un usuario reducido como `nobody`?**

Rompe el principio de mínimo privilegio. Si un atacante explota una vulnerabilidad en el script, obtendría control total del servidor. Con un usuario restringido como `nobody` queda limitado a los permisos mínimos: solo tendría acceso a los archivos del servicio y el resto del sistema queda protegido.

**¿Qué diferencia hay entre `Wants=`, `Requires=` y `After=`?**

- `Wants=`: el servicio intenta arrancar un servicio secundario, pero si ese no arranca, el principal arranca y funciona igualmente.
- `Requires=`: también arranca un servicio secundario, pero si este falla, el principal tampoco arranca y se detiene.
- `After=`: no arranca ningún otro servicio, solo marca el orden: si los dos se inician a la vez, el principal espera a que el otro termine.

**¿Cómo se validó la sintaxis del archivo `.service`?**

Con `sudo systemd-analyze verify techcorp-monitor.service`. Solo dio un aviso sobre la directiva `User` al usar `nobody`, sin errores de sintaxis, así que el archivo estaba correcto.
