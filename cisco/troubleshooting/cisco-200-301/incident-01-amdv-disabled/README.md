# Incident 01 - AMD-V Disabled

## Incident Information

| Parameter | Description |
|---|---|
| Incident ID | INC-001 |
| Incident Name | AMD-V Virtualization Disabled |
| Date | 2026-12-20 |
| Category | Infrastructure and Virtualization |
| Subcategory | Hardware Virtualization |
| Affected Component | GNS3 VM |
| Related Laboratory | Lab 02 - GNS3 VM Installation |
| Impact | Virtual Machine Unavailable |
| Priority | Medium |
| Severity | Medium |
| Environment | Personal Laboratory |
| Responsible | Brayan Yescas |
| Status | Resolved |

---

## Objective

Documentar el proceso de identificación, diagnóstico,
análisis de causa raíz, resolución y validación de
un incidente relacionado con la virtualización
por hardware AMD-V.

Establecer una referencia técnica reutilizable para
la resolución de incidentes similares en entornos
de infraestructura virtualizada.

---

## Environment

| Component | Description |
|---|---|
| Host Operating System | Microsoft Windows |
| Processor Manufacturer | AMD |
| Hypervisor | VMware Workstation 16 Player |
| Virtual Appliance | GNS3 VM |
| Firmware | BIOS / UEFI |
| Virtualization Technology | AMD-V |
| Firmware Configuration | SVM Mode |
| Security Technology | TPM |
| Learning Path | Cisco CCNA 200-301 |

### Affected Architecture

```text
            PHYSICAL HOST
            AMD Processor
                  |
              BIOS / UEFI
                  |
          SVM Mode: Disabled
                  |
              AMD-V
           Not Available
                  |
          Microsoft Windows
                  |
    VMware Workstation 16 Player
                  |
               GNS3 VM
                  |
           STARTUP FAILED
```

---

## Error Message

Durante el proceso de arranque de GNS3 VM,
VMware Workstation presentó el siguiente mensaje:

```text
Error while powering on:

This host supports AMD-V, but AMD-V is disabled.

This host does not support "AMD RVI"
hardware assisted MMU virtualization.

VMware Player does not support the user level
monitor on this host.

Module 'MonitorMode' power on failed.

Failed to start the virtual machine.
```

### Error Classification

| Parameter | Description |
|---|---|
| Error Type | Virtualization Error |
| Error Module | MonitorMode |
| Failure Stage | Virtual Machine Power On |
| Affected Technology | AMD-V |
| Service Availability | Unavailable |

---

## Problem Description

Durante la implementación de GNS3 VM mediante
VMware Workstation 16 Player, la máquina virtual
no pudo iniciar correctamente.

El hipervisor identificó que el procesador físico
soportaba la tecnología AMD-V, pero las capacidades
de virtualización por hardware no se encontraban
disponibles.

Como consecuencia, VMware Workstation no pudo
inicializar los recursos necesarios para ejecutar
GNS3 VM.

### Symptoms

- Imposibilidad de iniciar GNS3 VM.
- Error durante el proceso de Power On.
- AMD-V identificado como deshabilitado.
- Fallo del módulo MonitorMode.
- Entorno de laboratorio no disponible.

### Impact

El incidente impidió continuar con la implementación
de GNS3 VM y su posterior integración con GNS3 GUI.

El alcance del incidente se limitó al entorno
personal de laboratorio.

---

## Diagnostic Process

### Step 01 - Error Identification

Se analizó el mensaje generado por VMware
Workstation durante el arranque de GNS3 VM.

El mensaje permitió identificar una posible
restricción relacionada con la virtualización
por hardware.

### Step 02 - Technology Identification

Se identificaron las tecnologías involucradas
en el funcionamiento del entorno virtualizado.

| Technology | Description |
|---|---|
| AMD-V | Virtualización por hardware AMD. |
| SVM | Secure Virtual Machine. |
| AMD RVI | Virtualización asistida de memoria. |
| TPM | Trusted Platform Module. |
| KVM | Kernel-based Virtual Machine. |
| QEMU | Emulación y virtualización de sistemas. |

### Step 03 - Firmware Configuration Review

Se identificó que TPM se encontraba habilitado
en el firmware del equipo anfitrión.

Sin embargo, TPM y AMD-V cumplen funciones
diferentes dentro de la arquitectura del sistema.

| Technology | Function |
|---|---|
| TPM | Protección criptográfica y seguridad. |
| AMD-V | Virtualización por hardware. |
| SVM Mode | Habilitación de capacidades AMD-V. |

La habilitación de TPM no implica que las
extensiones de virtualización estén disponibles.

### Step 04 - SVM Mode Verification

Se accedió al firmware BIOS/UEFI del equipo
anfitrión para verificar la configuración
del procesador.

Se identificó que SVM Mode se encontraba
deshabilitado.

### Diagnostic Summary

```text
Virtual Machine Startup Failure
              |
              v
      VMware Error Analysis
              |
              v
      AMD-V Not Available
              |
              v
     BIOS / UEFI Verification
              |
              v
      SVM Mode: Disabled
              |
              v
      Root Cause Identified
```

---

## Root Cause

### Root Cause Analysis (RCA)

La causa raíz identificada del incidente fue
la deshabilitación de SVM Mode en el firmware
BIOS/UEFI del equipo anfitrión.

Esta configuración impedía que VMware Workstation
utilizara las capacidades de virtualización por
hardware AMD-V proporcionadas por el procesador.

### Cause Classification

| Parameter | Description |
|---|---|
| Root Cause | SVM Mode Disabled |
| Cause Category | Firmware Configuration |
| Affected Layer | Physical Infrastructure |
| Failure Type | Configuration Issue |
| Hardware Failure | Not identified |
| Software Failure | Not identified |

### 5 Whys Analysis

| Question | Answer |
|---|---|
| Why did GNS3 VM fail to start? | VMware no pudo inicializar el entorno virtualizado. |
| Why did VMware fail? | El módulo MonitorMode no pudo inicializarse. |
| Why did MonitorMode fail? | Las capacidades AMD-V no estaban disponibles. |
| Why was AMD-V unavailable? | SVM Mode se encontraba deshabilitado. |
| Why was SVM Mode disabled? | No se determinó el origen de la configuración previa. |

### Root Cause Statement

```text
Incorrect Firmware Configuration
              |
              v
      SVM Mode Disabled
              |
              v
       AMD-V Unavailable
              |
              v
     VMware Startup Failure
              |
              v
       GNS3 VM Unavailable
```

---

## Resolution

### Step 01 - Access BIOS / UEFI

Acceder al firmware BIOS/UEFI del equipo
anfitrión.

### Step 02 - Locate Virtualization Settings

Localizar la opción correspondiente a la
virtualización del procesador AMD.

Ruta de referencia:

```text
BIOS / UEFI
     |
     +-- Advanced
           |
           +-- CPU Configuration
                 |
                 +-- SVM Mode
```

La ubicación exacta puede variar dependiendo
del fabricante de la placa base.

### Step 03 - Enable SVM Mode

Modificar el parámetro SVM Mode.

```text
Previous Configuration:

SVM Mode: Disabled
```

```text
New Configuration:

SVM Mode: Enabled
```

### Step 04 - Save Firmware Configuration

Guardar los cambios realizados en el firmware.

### Step 05 - Restart Host System

Reiniciar el equipo anfitrión para aplicar
la nueva configuración.

### Step 06 - Start GNS3 VM

Abrir VMware Workstation 16 Player.

Seleccionar GNS3 VM e iniciar la máquina virtual.

### Corrected Architecture

```text
            PHYSICAL HOST
            AMD Processor
                  |
              BIOS / UEFI
                  |
           SVM Mode: Enabled
                  |
                AMD-V
              Available
                  |
          Microsoft Windows
                  |
    VMware Workstation 16 Player
                  |
               GNS3 VM
                  |
          STARTUP SUCCESSFUL
```

---

## Validation

Después de habilitar SVM Mode y reiniciar
el equipo anfitrión, se ejecutó nuevamente
el proceso de arranque de GNS3 VM.

La máquina virtual inició correctamente,
confirmando la resolución del incidente.

### Validation Results

| Validation | Result |
|---|---|
| SVM Mode Enabled | Passed |
| Host System Restart | Passed |
| VMware Power On | Passed |
| GNS3 VM Startup | Passed |
| GNS3 VM Interface Access | Passed |
| Nested Virtualization | Pending |
| KVM Support | Pending |
| GNS3 GUI Integration | Pending |

### Before and After

| Parameter | Before | After |
|---|---|---|
| SVM Mode | Disabled | Enabled |
| AMD-V | Unavailable | Available for VM startup |
| VMware Power On | Failed | Successful |
| GNS3 VM | Unavailable | Running |
| Incident Status | Open | Resolved |

La resolución confirma el funcionamiento del
arranque de GNS3 VM.

La disponibilidad de KVM y la virtualización
anidada deberán validarse de manera independiente.

---

## Evidence

### 01 - AMD-V Disabled Error

Mensaje de error generado por VMware Workstation
durante el intento de arranque de GNS3 VM.

![AMD-V Disabled Error](../../../assets/troubleshooting/cisco-200-301/incident-01-amdv-disabled/01-vmware-amdv-disabled-error.png)

### 02 - SVM Mode Enabled

Configuración de virtualización habilitada
en el firmware BIOS/UEFI.

Evidence pending.

### 03 - GNS3 VM Startup Success

Arranque exitoso de GNS3 VM después de aplicar
la corrección correspondiente.

![GNS3 VM Startup Success](../../../assets/troubleshooting/cisco-200-301/incident-01-amdv-disabled/03-gns3-vm-startup-success.png)

---

## Preventive Actions

Para reducir la probabilidad de incidentes
similares, se recomienda realizar las siguientes
validaciones antes de implementar un hipervisor:

- Verificar la compatibilidad del procesador.
- Revisar las configuraciones BIOS/UEFI.
- Confirmar la habilitación de AMD-V o Intel VT-x.
- Verificar la virtualización desde Windows.
- Validar los requisitos del hipervisor.
- Comprobar la compatibilidad de las versiones.
- Verificar la disponibilidad de recursos físicos.
- Documentar la configuración inicial.
- Validar la virtualización anidada cuando aplique.

### Pre-deployment Checklist

| Requirement | Validation |
|---|---|
| CPU Virtualization Support | Required |
| BIOS / UEFI Virtualization | Required |
| Hypervisor Compatibility | Required |
| Physical Memory | Required |
| Available Storage | Required |
| Nested Virtualization | When applicable |
| Network Configuration | Required |
| Technical Documentation | Required |

---

## Lessons Learned

- TPM y AMD-V son tecnologías independientes.
- La virtualización requiere compatibilidad
  entre hardware, firmware e hipervisor.
- Los mensajes de error proporcionan información
  fundamental para identificar una causa raíz.
- No todos los fallos de virtualización representan
  problemas de software o hardware.
- Una configuración incorrecta del firmware puede
  impedir la disponibilidad de servicios virtualizados.
- La resolución debe validarse mediante pruebas
  posteriores a la implementación de cambios.
- El arranque de una máquina virtual no garantiza
  la disponibilidad de virtualización anidada.
- La documentación de incidentes facilita la
  reutilización del conocimiento técnico.

### Knowledge Acquired

- Hardware Virtualization.
- AMD-V and SVM Mode.
- BIOS / UEFI Configuration.
- Hypervisor Troubleshooting.
- Root Cause Analysis.
- Incident Management.
- Technical Documentation.
- Knowledge Management.

---

## Conclusion

El incidente relacionado con la indisponibilidad
de AMD-V fue identificado, diagnosticado y
resuelto mediante la habilitación de SVM Mode
en el firmware BIOS/UEFI del equipo anfitrión.

La corrección permitió restablecer la capacidad
de VMware Workstation para iniciar GNS3 VM.

La documentación del incidente establece una
referencia técnica para futuras implementaciones
de infraestructura virtualizada y contribuye
a la construcción de una base de conocimientos
orientada a la resolución de problemas.

---

## Incident Status

| Parameter | Result |
|---|---|
| Incident Identified | Completed |
| Diagnostic Process | Completed |
| Root Cause Identified | Completed |
| Resolution Implemented | Completed |
| Resolution Validated | Completed |
| Knowledge Base Documentation | Pending publication |
| Final Status | RESOLVED |

**Incident Status:** RESOLVED
