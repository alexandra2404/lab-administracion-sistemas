# 8. Centralizar los eventos de Windows con Elasticsearch y Kibana

**Objetivo:** tener en un solo sitio los registros de un Windows Server, para poder buscarlos y analizarlos sin entrar en cada máquina.

## Entorno

- Ubuntu Server en VirtualBox con casi 9 GB de RAM, un disco de 100 GB para el sistema y otro de 5 GB para los datos de Elasticsearch (LVM).
- Elasticsearch y Kibana en el Ubuntu Server.
- Windows Server con Winlogbeat 8.17.4 enviando sus eventos al Ubuntu.

## 1. Los registros en Linux

Antes de montar nada, practiqué a buscar sucesos a mano en `/var/log/syslog` y `/var/log/auth.log` con `grep`: la creación de un usuario `elastic` con `useradd`, el cambio de su contraseña, su alta en el grupo `sudo` y su primer inicio de sesión. Ese usuario es el que luego ejecuta Elasticsearch, para no hacerlo con el de administración.

## 2. Un volumen propio para los datos

Elasticsearch guarda mucho, así que le di un disco aparte de 5 GB gestionado con LVM. Así, si se llena, no se queda sin espacio el sistema, y el volumen se puede ampliar más adelante:

```bash
sudo pvcreate /dev/sdb
sudo vgcreate logs-vg /dev/sdb
sudo lvcreate -L 4G -n elastic-lv logs-vg
sudo mkfs.ext4 /dev/logs-vg/elastic-lv
sudo mkdir -p /opt/elastic
sudo mount /dev/logs-vg/elastic-lv /opt/elastic
```

![Creación del volumen lógico](capturas/09-lvcreate.png)
*El volumen lógico elastic-lv de 4 GB.*

Para que se monte solo al arrancar, lo añadí a `/etc/fstab`:

![Entrada en fstab](capturas/09-fstab.png)
*La última línea monta el volumen en /opt/elastic en cada arranque.*

## 3. Elasticsearch y Kibana

Los instalé a mano (sin `apt`) en `/opt/elastic`, versión 8.17.4, con todo el directorio a nombre del usuario `elastic`. En `kibana.yml` cambié `server.host` a `0.0.0.0` para poder entrar desde otra máquina, y enlacé Kibana con Elasticsearch con el token que genera este al arrancar por primera vez.

![Acceso a Kibana](capturas/09-kibana-login.png)
*La pantalla de acceso de Kibana desde el navegador, en el puerto 5601.*

## 4. Enviar los eventos de Windows con Winlogbeat

En el Windows Server instalé Winlogbeat, el agente que lee el Visor de eventos y lo manda a Elasticsearch. En `winlogbeat.yml` puse la dirección de Elasticsearch y de Kibana, cargué la configuración inicial y arranqué el servicio:

![Servicio de Winlogbeat](capturas/09-winlogbeat-servicio.png)
*Winlogbeat funcionando como servicio en Windows Server.*

## 5. Ver los eventos en Kibana

Creé en Kibana una vista de datos (`winlog*`) y desde Discover ya se ven los eventos del servidor Windows, con sus campos para filtrar por equipo, tipo de evento o fecha:

![Eventos de Windows en Kibana](capturas/09-discover-winlog.png)
*Los eventos del Windows Server en Discover.*
