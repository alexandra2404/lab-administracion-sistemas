# 1. Active Directory: FSMO, auditoría, papelera y copias de seguridad

Dominio `techcorp.local` sobre Windows Server. La idea de la práctica era preparar el directorio para que la empresa pueda seguir funcionando si algo falla y para saber quién cambia qué.

## Entorno

- Dos máquinas virtuales con Windows Server: el controlador de dominio principal de `techcorp.local` y un segundo servidor que uní al dominio y promoví a controlador.

## Roles FSMO

Con `netdom query fsmo` vi que los 5 roles estaban en mi servidor principal. Para poder mover alguno necesitaba un segundo controlador de dominio, así que monté otro Windows Server, lo uní al dominio y lo promoví a DC.

Después pasé el rol de PDC Emulator al secundario:

```powershell
Move-ADDirectoryServerOperationMasterRole -Identity "DC-SECUNDARI-CV" -OperationMasterRole PDCEmulator
netdom query fsmo
```

Si el principal se rompiera del todo, el secundario tendría que quedarse los roles a la fuerza (`-Force`). En ese caso, el servidor antiguo no se puede volver a conectar a la red tal cual, porque seguiría creyendo que tiene los roles. Habría que formatearlo y limpiar sus metadatos del AD.

![El PDC Emulator ya en el controlador secundario](capturas/01-roles-fsmo.png)
*El PDC Emulator ya en el controlador secundario*

## Auditoría

Creé una GPO solo para auditoría y activé dos cosas: la administración de cuentas de usuario (aciertos y errores) y los cambios en el servicio de directorio (aciertos). Después de un `gpupdate /force`, creé un usuario de prueba, lo borré y fui buscando los eventos en el Visor de eventos:

- 4720: se crea la cuenta
- 4722: se habilita
- 4724: se le pone contraseña
- 4738: se modifica
- 4726: se elimina

![Evento 4720: creación del usuario de prueba, registrada por la auditoría](capturas/01-evento-4720.png)
*Evento 4720: creación del usuario de prueba, registrada por la auditoría*

## Papelera de AD y copia del System State

```powershell
Enable-ADOptionalFeature -Identity 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'techcorp.local'
Get-ADObject -Filter 'samaccountname -eq "usuarioprueba"' -IncludeDeletedObjects | Restore-ADObject
Install-WindowsFeature Windows-Server-Backup
wbadmin start systemstatebackup -backupTarget:E:
```

Con la papelera activada, borré un usuario y lo recuperé con su mismo SID y todos sus atributos. Después hice una copia del estado del sistema en un segundo disco.

![Usuario borrado, encontrado en la papelera y restaurado](capturas/01-papelera-restaurar.png)
*Usuario borrado, encontrado en la papelera y restaurado*

![Copia del System State terminada con wbadmin](capturas/01-backup-system-state.png)
*Copia del System State terminada con wbadmin*

## Diagnóstico

Pasé `dcdiag /v /f:C:\diagnostics_dc.txt` para revisar la salud del controlador.

Una pregunta de la práctica era la diferencia entre restauración autoritativa y no autoritativa. En la no autoritativa, el DC restaurado vuelve a un estado anterior y después recibe de los demás los cambios más nuevos. La autoritativa sirve, por ejemplo, para recuperar algo que se borró sin querer y cuyo borrado ya se había replicado: marcas lo restaurado como la versión buena y se copia al resto.

Todas las pruebas las hice con una cuenta y una OU creadas solo para eso, para no meter ruido en los registros.
