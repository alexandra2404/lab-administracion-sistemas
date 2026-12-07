# 2. Estructura de Active Directory con PowerShell

Primera práctica del curso: montar desde cero la organización del dominio `techcorp.local` usando PowerShell en lugar de la consola gráfica, para que se pueda repetir y documentar.

## Entorno

- Una máquina virtual con Windows Server como controlador del dominio `techcorp.local`.
- Todo hecho desde PowerShell con el módulo ActiveDirectory.

## Unidades organizativas

Separé por un lado los departamentos y por otro los recursos (grupos y equipos), todo colgando de una OU principal:

```
TechCorp
├── Departamentos
│   ├── Sistemas
│   ├── Desarrollo
│   └── Soporte_Tecnico
└── Recursos
    ├── Grupos_Seguridad
    └── Equipos
```

```powershell
New-ADOrganizationalUnit -Name "TechCorp" -Path "DC=techcorp,DC=local"
New-ADOrganizationalUnit -Name "Departamentos" -Path "OU=TechCorp,DC=techcorp,DC=local"
New-ADOrganizationalUnit -Name "Sistemas" -Path "OU=Departamentos,OU=TechCorp,DC=techcorp,DC=local"
# ...igual con el resto
```

## Grupos con el modelo AGDLP

La idea de AGDLP es no dar nunca permisos directamente a los usuarios: los usuarios van a grupos globales por departamento, esos grupos entran en un grupo de dominio local, y es ese grupo el que tiene el permiso sobre el recurso. Así, cuando entra o se va alguien, solo hay que tocar su pertenencia al grupo.

```powershell
New-ADGroup -Name "GG_Sistemas" -GroupScope Global -GroupCategory Security `
  -Path "OU=Grupos_Seguridad,OU=Recursos,OU=TechCorp,DC=techcorp,DC=local"
New-ADGroup -Name "DL_Acceso_Servidores" -GroupScope DomainLocal -GroupCategory Security `
  -Path "OU=Grupos_Seguridad,OU=Recursos,OU=TechCorp,DC=techcorp,DC=local"

Add-ADGroupMember -Identity "DL_Acceso_Servidores" -Members "GG_Sistemas", "GG_Desarrollo", "GG_Soporte_Tecnico"
```

![Los tres grupos globales dentro de DL_Acceso_Servidores](capturas/04-agdlp-grupos.png)
*Los tres grupos globales dentro de DL_Acceso_Servidores*

## Delegación al equipo de soporte

El equipo de soporte tenía que poder restablecer contraseñas y desbloquear cuentas de los departamentos, pero sin ser administradores del dominio. Lo hice con `dsacls`:

```powershell
# Restablecer contraseñas
dsacls "OU=Departamentos,OU=TechCorp,DC=techcorp,DC=local" /I:S /G "TECHCORP\GG_Soporte_Tecnico:CA;Reset Password;user"
# Desbloquear cuentas (escribir el atributo lockoutTime)
dsacls "OU=Departamentos,OU=TechCorp,DC=techcorp,DC=local" /I:S /G "TECHCORP\GG_Soporte_Tecnico:WP;lockoutTime;user"
# Comprobar
dsacls "OU=Departamentos,OU=TechCorp,DC=techcorp,DC=local" | Select-String -Pattern "GG_Soporte_Tecnico" -Context 0,4
```

`/I:S` hace que el permiso se herede solo a los objetos de dentro y no a la propia OU.

![Permisos delegados al grupo de soporte, comprobados con dsacls](capturas/04-delegacion-dsacls.png)
*Permisos delegados al grupo de soporte, comprobados con dsacls*

## Alta de usuarios desde un CSV

Preparé un `usuaris_alta.csv` con las columnas `samAccountName, givenName, sn, departamento, titulo, OU` y un script que lo lee con `Import-Csv` y crea cada usuario en su OU. Antes de crear cada uno comprueba si ya existe, para que se pueda lanzar varias veces sin duplicar ni dar errores:

```powershell
foreach ($U in $Usuarios) {
    if (-not (Get-ADUser -Filter "SamAccountName -eq '$($U.samAccountName)'")) {
        New-ADUser ...
    }
}
```

![Usuarios creados desde el CSV con su departamento y su puesto](capturas/04-usuarios-desde-csv.png)
*Usuarios creados desde el CSV con su departamento y su puesto*
