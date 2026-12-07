# 7. Windows Server sobre RAID 1

**Objetivo:** instalar Windows Server 2022 en dos discos en espejo, de forma que si uno se rompe el servidor siga arrancando desde el otro.

## Entorno

- VirtualBox, con una máquina virtual de dos discos de 50 GB.
- Windows Server 2022, con `diskpart` y el Administrador de discos.

## 1. Primer intento: el espejo antes de instalar

La máquina virtual tenía dos discos de 50 GB. En la pantalla de instalación abrí una consola con `Shift + F10` y con `diskpart` convertí los dos discos a dinámicos y creé los volúmenes en espejo:

```
convert dynamic
create volume mirror disk 0,1 size=550
create volume mirror disk 0,1
```

![Volúmenes en espejo con diskpart](capturas/08-diskpart-espejo.png)
*Los dos volúmenes en espejo creados y formateados desde diskpart.*

Al seguir con la instalación, el instalador no dejaba usar esos volúmenes dinámicos y daba error al formatear. Tuve que limpiar los dos discos e instalar Windows de forma normal en el disco 0, para crear el espejo después.

## 2. El espejo desde el sistema ya instalado

Con el sistema en marcha, inicialicé el segundo disco con tabla GPT y creé en él con `diskpart` su propia partición de arranque EFI en FAT32, a la que copié el contenido de la partición EFI del disco 0. Después, desde el Administrador de discos, añadí el reflejo del disco de sistema en el disco 1:

![Agregar reflejo](capturas/08-agregar-reflejo.png)
*Agregar reflejo del volumen C: en el disco 1.*

![Sincronización del espejo](capturas/08-sincronizando.png)
*Los dos discos sincronizándose.*

Para que los dos discos puedan arrancar el sistema por su cuenta, creé los archivos de arranque en las particiones EFI de ambos:

```
bcdboot C:\Windows /s S: /f UEFI
bcdboot C:\Windows /s T: /f UEFI
```

![Archivos de arranque en los dos discos](capturas/08-bcdboot.png)
*bootmgfw.efi presente en las particiones de arranque de los dos discos.*

## 3. Prueba: quitar un disco

Con el espejo terminado, apagué la máquina y quité el disco 1 desde VirtualBox. El servidor arrancó con el disco 0 y el Administrador de discos marcaba el volumen con **error de redundancia**: sigue funcionando, pero ya sin copia.

![Error de redundancia](capturas/08-error-redundancia.png)
*Con un disco menos, el volumen sigue en marcha y avisa del error de redundancia.*

Después hice la prueba al revés, dejando solo el disco 1. En esta máquina no llegó a arrancar:

![Fallo de arranque](capturas/08-fallo-arranque.png)
*Arrancando solo con el disco 1: Windows no encuentra el dispositivo de arranque.*

En otra máquina virtual en la que había seguido los mismos pasos, sí arrancó solo con el segundo disco:

![Arranque desde el segundo disco](capturas/08-arranque-segundo-disco.png)
*En la otra máquina, el sistema arranca desde el segundo disco.*
