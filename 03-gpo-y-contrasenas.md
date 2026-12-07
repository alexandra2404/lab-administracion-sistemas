# 3. Directivas de grupo y política de contraseñas

Sobre la estructura de la práctica anterior, configuré varias GPO para los puestos de trabajo y una política de contraseñas más estricta para el personal técnico.

## Entorno

- El mismo controlador de dominio de la práctica anterior, con Windows Server y la estructura de OU ya creada.
- Las GPO se gestionan desde la consola de Administración de directivas de grupo.

## Bloqueo de USB

GPO `GPO_Restriccions_Estacions`, en Configuración del equipo > Plantillas administrativas > Sistema > Acceso de almacenamiento extraíble, con "Todas las clases de almacenamiento extraíble: denegar acceso a todo".

El equipo de Sistemas sí necesita usar USB, así que en vez de sacar sus cuentas de la OU de departamentos usé el **filtrado de seguridad**: quité el permiso "Aplicar directiva" al grupo `GG_Sistemas` en la pestaña de delegación de la GPO (opciones avanzadas). Con `gpresult /h informe_gpo.html` comprobé a quién se aplicaba y a quién no.

![GG_Sistemas con "Aplicar directiva de grupo" denegado](capturas/05-filtrado-seguridad.png)
*GG_Sistemas con "Aplicar directiva de grupo" denegado*

## Unidades de red

Con una sola GPO (`GPO_Entorn_Treball`) y preferencias de asignación de unidades:

- `S:` apunta a `\\DC-TECHCORP\Compartit` para todo el mundo.
- `T:` apunta a `\\DC-TECHCORP\Sistemes$` solo para el grupo `GG_Sistemas`, usando **destino de nivel de elemento** (Item-Level Targeting). El `$` del final oculta el recurso al navegar por la red.

Así no hace falta una GPO por grupo: la misma directiva decide qué unidades monta según quién inicia sesión.

![La unidad T: solo se asigna a los miembros de GG_Sistemas](capturas/05-item-level-targeting.png)
*La unidad T: solo se asigna a los miembros de GG_Sistemas*

## Bloqueo de pantalla

En la misma GPO, el protector de pantalla se activa a los 10 minutos de inactividad y pide la contraseña para volver.

## Contraseñas para el personal técnico (PSO)

La política de contraseñas del dominio es igual para todos, pero las cuentas técnicas tienen más permisos y deben ser más exigentes. Para eso están las directivas de contraseña específicas (Fine-Grained Password Policies):

```powershell
New-ADFineGrainedPasswordPolicy -Name "PSO_Tecnics" -Precedence 10 `
  -MinPasswordLength 12 -PasswordHistoryCount 10 -MaxPasswordAge "30.00:00:00" `
  -LockoutThreshold 3 -LockoutObservationWindow "00:15:00" -LockoutDuration "00:15:00" `
  -ComplexityEnabled $true -ReversibleEncryptionEnabled $false

Add-ADFineGrainedPasswordPolicySubject -Identity "PSO_Tecnics" -Subjects "GG_Sistemas"
```

Mínimo 12 caracteres, no repetir las últimas 10, caducidad a los 30 días y bloqueo de 15 minutos después de 3 intentos fallidos.

![La PSO aplicada a un usuario técnico](capturas/05-pso-tecnicos.png)
*La PSO aplicada a un usuario técnico*
