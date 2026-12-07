# 9. Auditoría en Windows y Linux

**Objetivo:** saber quién accede a un archivo importante y detectar intentos de inicio de sesión fallidos, en Windows y en Linux.

## Entorno

- Windows Server y un cliente Windows del dominio, para la auditoría del archivo.
- El Ubuntu Server de la práctica anterior, con auditd, Auditbeat, Elasticsearch y Kibana.

## 1. Auditar un archivo en Windows Server

Creé la carpeta `C:\Seguro` con un archivo `topsecurity.txt`. En sus propiedades de seguridad, en Opciones avanzadas > Auditoría, añadí una entrada para los usuarios del dominio que registra tanto los accesos correctos como los fallidos. Cada vez que alguien abre el archivo, Windows deja el evento **4663** en el registro de Seguridad, con la cuenta y la hora.

## 2. Auditar un archivo en Linux con auditd

En Ubuntu instalé `auditd` y le puse una regla para vigilar la lectura, la escritura y el acceso a un archivo de prueba, con una etiqueta para encontrarla después. Al escribir en el archivo, el acceso queda registrado y se busca por la etiqueta:

```bash
sudo apt install auditd audispd-plugins -y
echo "Auditoria practica 1 ra7" >> ~/Desktop/practica7audit.txt
sudo ausearch -k auditoria_p6
```

Cada registro lleva la hora en formato Unix dentro del campo `msg=audit(...)`.

## 3. Auditbeat: los eventos de Linux en Kibana

Para no tener que buscar a mano, instalé Auditbeat 8.17.4 en el mismo Ubuntu donde estaban Elasticsearch y Kibana. Lo configuré para enviar a los dos, cargué los paneles que trae preparados (`auditbeat setup -e`) y lo arranqué.

El panel **System Overview** resume en una pantalla los equipos, inicios de sesión, procesos y cambios del sistema:

![System Overview](capturas/10-system-overview.png)
*Resumen del sistema Ubuntu en Kibana.*

Para probar el panel de inicios de sesión, intenté entrar como `root` con una contraseña incorrecta y con un usuario que no existe:

![Intentos de inicio de sesión fallidos](capturas/10-intentos-fallidos.png)
*Los intentos fallidos desde la terminal.*

![Panel de inicios de sesión](capturas/10-login-dashboard.png)
*Kibana registra los dos intentos fallidos de root, con la hora y el equipo.*

Por último, comprobé con `ps aux | grep auditbeat` lo que consume el agente: alrededor de un 5,6 % de CPU y un 1,4 % de la memoria de la máquina, bastante poco para lo que aporta.
