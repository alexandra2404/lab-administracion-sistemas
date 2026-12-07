# 4. Controlador de dominio con Samba 4

En esta práctica monté un Active Directory sin Windows Server, con Samba 4 en Ubuntu Server, y después uní un Windows cliente al dominio.

## Entorno

- VirtualBox, con las máquinas en red interna.
- Servidor `dc1-cvr`: Ubuntu Server 24.04 LTS con Samba 4 como controlador de dominio.
- Un cliente Windows que se une al dominio.

## Preparar el servidor

Le cambié el nombre con `hostnamectl set-hostname dc1-cvr`, le puse IP fija con netplan y DNS a `127.0.0.1`, y añadí el nombre completo en `/etc/hosts`.

Lo que más me costó fue el DNS. Ubuntu trae `systemd-resolved`, que ocupa el puerto 53, y Samba necesita ese puerto para su propio DNS. Tuve que pararlo, deshabilitarlo y crear un `/etc/resolv.conf` fijo apuntando a `127.0.0.1`.

Para instalar los paquetes activé un momento una tarjeta en NAT y luego la quité:

```bash
sudo apt install samba smbclient krb5-user ldb-tools
```

## Crear el dominio

```bash
sudo mv /etc/samba/smb.conf /etc/samba/smb.conf.backup
sudo samba-tool domain provision
sudo cp /var/lib/samba/private/krb5.conf /etc/krb5.conf
```

Un controlador de dominio Samba no usa `smbd`, `nmbd` ni `winbind` por separado, sino un servicio único:

```bash
sudo systemctl stop smbd nmbd winbind
sudo systemctl mask smbd nmbd winbind
sudo systemctl unmask samba-ad-dc
sudo systemctl enable --now samba-ad-dc
```

## Comprobaciones

```bash
kinit administrator@TECHCORP.LOCAL
klist
host -t SRV _ldap._tcp.techcorp.local
host -t SRV _kerberos._udp.techcorp.local
```

Me dio el ticket de Kerberos y los registros SRV respondían: LDAP en el 389 y Kerberos en el 88. Con `samba-tool` creé un grupo y un usuario, y metí el usuario en el grupo.

![Ticket de Kerberos del administrador del dominio](capturas/02-kerberos-klist.png)
*Ticket de Kerberos del administrador del dominio*

## Unir el cliente Windows

Puse como único DNS del Windows la IP del servidor Samba, comprobé con `nslookup techcorp.local` que lo encontraba y lo uní al dominio. Al reiniciar entré con el usuario del dominio y `whoami` lo confirmaba.

Lo que me quedó claro es que Active Directory son LDAP, Kerberos y DNS trabajando juntos. Si el DNS no va bien, no funciona nada.

![El cliente Windows unido al dominio de Samba](capturas/02-union-dominio.png)
*El cliente Windows unido al dominio de Samba*

![Sesión iniciada con un usuario del dominio](capturas/02-whoami-dominio.png)
*Sesión iniciada con un usuario del dominio*
