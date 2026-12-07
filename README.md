# Administración de sistemas

Prácticas de administración de sistemas en las que he trabajado tanto con Windows Server como con Linux, en el lado del servidor y en el de los clientes. Son casos con problemáticas realistas de una empresa, y con ellas he aprendido cómo se monta una infraestructura de principio a fin: primero la estructura del dominio, luego las políticas y los permisos, después los servicios, y por último dejarlo todo automatizado, auditado y con copias de seguridad.

**Windows Server y Active Directory**
1. [Active Directory: FSMO, auditoría, papelera y copias](01-active-directory-windows.md)
2. [Estructura de AD con PowerShell: OUs, AGDLP, delegación y altas desde CSV](02-active-directory-powershell.md)
3. [GPO y política de contraseñas para técnicos](03-gpo-y-contrasenas.md)

**Linux**
4. [Controlador de dominio con Samba 4 en Ubuntu](04-samba-ad-dc.md)
5. [Servicios con systemd y un servicio propio](05-servicio-systemd-propio.md)
6. [Tareas programadas con systemd timers](06-systemd-timers.md)

**Almacenamiento, monitorización y auditoría**
7. [Windows Server sobre RAID 1](07-raid1-windows-server.md)
8. [Centralizar los eventos de Windows con Elasticsearch y Kibana](08-monitorizacion-elk-winlogbeat.md)
9. [Auditoría en Windows y Linux](09-auditoria-windows-linux.md)
10. [Otras prácticas: almacenamiento, permisos, dominios y acceso remoto](10-otras-practicas.md)

Los archivos de systemd de los timers están en la carpeta `systemd/`. Los scripts de copias, limpieza y alertas (Bash y PowerShell) tienen su propio repositorio: [automatizacion-sistemas](https://github.com/alexandra2404/automatizacion-sistemas). El proyecto en grupo GlaciaNova también tiene el suyo: [proyecto-glacianova](https://github.com/alexandra2404/proyecto-glacianova).
