# Incident 02 - GNS3 VM Not Detected

## Incident Information

| Parameter | Description |
|---|---|
| Incident ID | INC-002 |
| Date | 2026-12-20 |
| Category | Infrastructure and Virtualization |
| Affected Component | GNS3 GUI |
| Related Laboratory | Lab 02 - GNS3 VM Installation |
| Status | Resolved - VM Detection |

---

## Environment

| Component | Description |
|---|---|
| Operating System | Windows 10 |
| Hypervisor | VMware Workstation 16 Player |
| GNS3 VM Version | 2.2.63 |
| Virtualization | AMD-V |
| Management Tool | VMware VMrun |
| Command Interpreter | PowerShell |
| Network Adapter | VMware VMnet1 |
| Security Software | Avast Premium Security |

---

## Problem Description

Después de importar GNS3 VM en VMware Workstation,
la máquina virtual no aparecía en la lista de máquinas
disponibles dentro de GNS3 GUI.

GNS3 detectaba otras máquinas virtuales, pero intentaba
utilizar CentOS Stream 10 en lugar de GNS3 VM.

La máquina virtual podía iniciar correctamente desde
VMware Workstation, pero no era detectada por GNS3 GUI.

---

## Diagnostic Process

### 01 - VMware Configuration

Se consultaron las referencias de máquinas virtuales
almacenadas en VMware Workstation Player.

```powershell
Get-Content "$env:APPDATA\VMware\preferences.ini" |
Select-String "GNS3|\.vmx"
```

Result:

```text
pref.mruVM1.filename = "C:\Users\RUSH R7\GNS3\GNS3 VM.vmx"
pref.mruVM1.displayName = "GNS3 VM"
```

### 02 - VMX File Verification

Se verificó la existencia del archivo VMX.

```powershell
Test-Path "$env:USERPROFILE\GNS3\GNS3 VM.vmx"
```

Result:

```text
True
```

Se consultaron los parámetros de configuración.

```powershell
Get-Content "$env:USERPROFILE\GNS3\GNS3 VM.vmx" |
Select-String "displayName|guestOS|virtualHW.version|vhv.enable"
```

Result:

```text
displayname = "GNS3 VM"
guestos = "ubuntu-64"
virtualhw.version = "9"
vhv.enable = "true"
```

### 03 - VMware VMrun Verification

Se verificó la disponibilidad de VMware VMrun.

```powershell
Get-ChildItem "C:\Program Files (x86)\VMware" `
-Filter vmrun.exe -Recurse
```

Se consultaron las máquinas virtuales en ejecución.

```powershell
& "C:\Program Files (x86)\VMware\VMware Player\vmrun.exe" -T player list
```

Result:

```text
Total running VMs: 1
C:\Users\RUSH R7\GNS3\GNS3 VM.vmx
```

### 04 - Network Connectivity

Se obtuvo la dirección IP de GNS3 VM.

```powershell
& "C:\Program Files (x86)\VMware\VMware Player\vmrun.exe" `
-T player getGuestIPAddress "$env:USERPROFILE\GNS3\GNS3 VM.vmx"
```

Result:

```text
192.168.92.129
```

Se verificó la conectividad mediante ICMP y TCP.

```powershell
ping 192.168.92.129
```

```powershell
Test-NetConnection -ComputerName 192.168.92.129 -Port 80
```

Results:

```text
Packet Loss: 0%
TcpTestSucceeded: True
```

### 05 - REST API Validation

Después de actualizar GNS3 VM, su dirección IP cambió
a 192.168.92.128.

Se verificó el funcionamiento de GNS3 Server.

```powershell
Invoke-RestMethod -Uri "http://192.168.92.128/v2/version"
```

Result:

```text
local  version
-----  -------
False  2.2.63
```

### 06 - Storage Location Analysis

Se consultaron las máquinas virtuales almacenadas
en el directorio habitual de VMware.

```powershell
Get-ChildItem "$env:USERPROFILE\Documents\Virtual Machines" `
-Recurse -Filter "*.vmx" |
Select-Object FullName
```

Se identificó que GNS3 VM estaba almacenada en una
ubicación diferente a las demás máquinas virtuales.

---

## Root Cause

La causa probable del incidente estuvo relacionada
con la ubicación de almacenamiento de GNS3 VM y
su descubrimiento desde GNS3 GUI.

Original location:

```text
C:\Users\RUSH R7\GNS3\
```

Corrected location:

```text
C:\Users\RUSH R7\Documents\Virtual Machines\GNS3 VM\
```

La reubicación permitió resolver el problema de detección.

No se verificó el mecanismo interno de búsqueda de GNS3,
por lo que la causa se considera probable.

---

## Resolution

1. Deshabilitar temporalmente la integración de GNS3 VM.
2. Apagar correctamente la máquina virtual.
3. Cerrar GNS3 GUI y VMware Workstation.
4. Reubicar los archivos de GNS3 VM.
5. Abrir el archivo VMX desde la nueva ubicación.
6. Iniciar GNS3 GUI.
7. Acceder a Edit > Preferences > GNS3 VM.
8. Actualizar la lista mediante Refresh.
9. Seleccionar GNS3 VM.

No fue necesario deshabilitar Avast ni modificar
las reglas del firewall.

---

## Validation

| Validation | Result |
|---|---|
| VMX File | PASS |
| VMware VMrun | PASS |
| Virtual Machine Startup | PASS |
| IP Connectivity | PASS |
| TCP Port 80 | PASS |
| REST API | PASS |
| VM Detection | PASS |
| Final GUI Integration | PENDING |
| KVM Support | PENDING |

GNS3 VM apareció correctamente dentro de la lista
de máquinas virtuales disponibles en GNS3 GUI.

---

## Conclusion

El problema de detección de GNS3 VM fue resuelto
mediante un proceso de diagnóstico por capas.

Se utilizaron herramientas de administración,
análisis de configuración, pruebas ICMP, validación
TCP y consultas a una API REST.

La reubicación de la máquina virtual permitió
restablecer su detección desde GNS3 GUI.

Este incidente demuestra la importancia de verificar
las configuraciones antes de reinstalar aplicaciones
o modificar los controles de seguridad.

**Incident Status: RESOLVED - VM DETECTION**
