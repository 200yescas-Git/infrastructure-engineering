# Lab 02 - GNS3 VM Installation

## 📌 Objective

Implementar GNS3 VM mediante VMware Workstation,
estableciendo un entorno virtualizado para la
ejecución de dispositivos, sistemas operativos
y appliances de red.

Integrar GNS3 VM con GNS3 GUI para proporcionar
una plataforma de emulación orientada al desarrollo
de laboratorios prácticos de Cisco CCNA 200-301.

### Specific Objectives

- Comprender el funcionamiento de GNS3 VM.
- Identificar los componentes de su arquitectura.
- Descargar el appliance desde fuentes oficiales.
- Importar GNS3 VM mediante formato OVA.
- Configurar los recursos de hardware virtual.
- Comprender la virtualización anidada.
- Identificar los adaptadores de red virtuales.
- Integrar GNS3 VM con GNS3 GUI.
- Validar la comunicación cliente-servidor.
- Verificar la disponibilidad de QEMU y KVM.
- Identificar posibles problemas de configuración.

---

## 🖥️ Environment

### Software Environment

| Component | Description |
|---|---|
| Host Operating System | Microsoft Windows |
| Hypervisor | VMware Workstation |
| Client Application | GNS3 GUI |
| Virtual Appliance | GNS3 VM |
| Guest Operating System | Linux |
| Virtual Appliance Format | OVA |
| Virtualization Technology | VMware / QEMU / KVM |
| Hypervisor Type | Type 2 |
| Architecture | Client-Server |
| Learning Path | Cisco CCNA 200-301 |
| Environment | Personal Laboratory |

### Software Versions

| Software | Version |
|---|---|
| Microsoft Windows | Pending |
| VMware Workstation | Pending |
| GNS3 GUI | Pending |
| GNS3 VM | Pending |

### Virtual Hardware

| Resource | Configuration |
|---|---|
| Virtual CPU | Pending |
| Virtual Memory | Pending |
| Virtual Storage | Pending |
| Network Adapter 1 | Pending validation |
| Network Adapter 2 | Pending validation |
| Nested Virtualization | Pending validation |
| KVM Support | Pending validation |

### Prerequisites

- GNS3 GUI instalado.
- VMware Workstation instalado.
- GNS3 VM descargada para VMware Workstation.
- Espacio de almacenamiento disponible.
- Recursos suficientes de CPU y memoria RAM.
- Virtualización por hardware habilitada.
- Versiones compatibles de GNS3 GUI y GNS3 VM.

### Official Download Sources

| Resource | Official Source |
|---|---|
| GNS3 Official Website | https://www.gns3.com/ |
| GNS3 VM Download | https://www.gns3.com/software/download-vm |
| GNS3 Official Releases | https://github.com/GNS3/gns3-gui/releases |
| GNS3 VM Repository | https://github.com/GNS3/gns3-vm |
| GNS3 Server Repository | https://github.com/GNS3/gns3-server |
| GNS3 Appliance Registry | https://github.com/GNS3/gns3-registry |
| GNS3 Documentation | https://docs.gns3.com/ |
| VMware Support Portal | https://support.broadcom.com/ |

### GNS3 VM Architecture

GNS3 VM es un appliance virtual preconfigurado
que proporciona un entorno Linux para ejecutar
dispositivos y appliances de red.

Permite separar la interfaz gráfica de los
procesos de emulación y virtualización.

```text
                    PHYSICAL HOST
                  Microsoft Windows
                          |
          +---------------+---------------+
          |                               |
      GNS3 GUI                    VMware Workstation
          |                               |
   Local Controller                       |
          |                           GNS3 VM
          |                               |
          +------ Communication ----------+
                                          |
                                     GNS3 Server
                                          |
                 +------------+-----------+----------+
                 |            |           |          |
               QEMU       Dynamips       VPCS      Docker
                 |
                KVM
                 |
          Virtual Appliances
```

Los componentes disponibles dependen de la versión
de GNS3 VM y de las capacidades del equipo físico.

### Architecture Components

#### GNS3 GUI

Interfaz gráfica que permite crear, administrar
y configurar topologías de red.

#### GNS3 Server

Componente encargado de gestionar los proyectos,
dispositivos y procesos de emulación.

#### GNS3 VM

Entorno virtualizado que proporciona los recursos
necesarios para ejecutar appliances compatibles.

#### VMware Workstation

Hipervisor que permite ejecutar GNS3 VM sobre
el sistema operativo anfitrión.

#### QEMU

Tecnología de emulación y virtualización utilizada
para ejecutar diferentes sistemas operativos
y dispositivos virtuales.

#### KVM

Kernel-based Virtual Machine es una tecnología
de virtualización integrada en Linux que permite
utilizar aceleración por hardware.

#### Dynamips

Emulador utilizado para ejecutar determinadas
plataformas clásicas de Cisco IOS.

#### VPCS

Herramienta ligera para representar equipos
finales y realizar pruebas de conectividad.

#### Nested Virtualization

Tecnología que permite ejecutar cargas virtualizadas
dentro de una máquina virtual utilizando las
capacidades de virtualización del procesador físico.

```text
Physical CPU
     |
Intel VT-x / AMD-V
     |
VMware Workstation
     |
GNS3 VM
     |
QEMU / KVM
     |
Virtual Network Appliances
```

---

## 💻 Commands Used

### Windows Host Commands

| Command | Description |
|---|---|
| systeminfo | Consultar información del sistema anfitrión. |
| Get-CimInstance | Consultar información del hardware. |
| Get-NetAdapter | Identificar adaptadores de red. |
| ipconfig /all | Consultar la configuración IP. |
| Get-FileHash | Calcular el hash de los archivos. |
| ping | Comprobar conectividad ICMP. |
| Test-NetConnection | Validar conectividad TCP. |

### GNS3 VM Commands

| Command | Description |
|---|---|
| hostname | Consultar el nombre del sistema. |
| uname | Consultar información del kernel. |
| lscpu | Identificar características del procesador. |
| free | Consultar memoria disponible. |
| lsblk | Identificar dispositivos de almacenamiento. |
| df | Consultar utilización del almacenamiento. |
| ip | Consultar interfaces y direccionamiento IP. |
| lsmod | Consultar módulos del kernel. |
| ss | Identificar servicios y puertos en escucha. |
| ls | Verificar archivos y dispositivos del sistema. |

---

## 📝 Syntax

### Host System Information

```powershell
systeminfo
```

### Processor Information

```powershell
Get-CimInstance Win32_Processor
```

### Network Adapters

```powershell
Get-NetAdapter
```

### IP Configuration

```powershell
ipconfig /all
```

### File Integrity Verification

```powershell
Get-FileHash -Path "<file-path>" -Algorithm SHA256
```

### Network Connectivity

```powershell
ping <gns3-vm-ip>
```

### TCP Connectivity

```powershell
Test-NetConnection -ComputerName <gns3-vm-ip> -Port <port>
```

### Linux Hostname

```bash
hostname
```

### Kernel Information

```bash
uname -a
```

### CPU Information

```bash
lscpu
```

### Memory Information

```bash
free -h
```

### Block Devices

```bash
lsblk
```

### Storage Utilization

```bash
df -h
```

### Network Interfaces

```bash
ip -br address
```

### Routing Table

```bash
ip route
```

### Virtualization Extensions

```bash
grep -E 'vmx|svm' /proc/cpuinfo
```

### KVM Kernel Modules

```bash
lsmod | grep kvm
```

### KVM Device Verification

```bash
ls -l /dev/kvm
```

### Listening Services

```bash
ss -lnt
```

---

## ⚙️ Main Options

### VMware Virtual Hardware

| Option | Description |
|---|---|
| Memory | Memoria RAM asignada a GNS3 VM. |
| Processors | Recursos de procesamiento virtual. |
| Hard Disk | Almacenamiento virtual del appliance. |
| Network Adapter | Interfaz de red virtual. |
| NAT | Acceso a redes externas mediante el host. |
| Host-Only | Comunicación privada entre host y VM. |
| Nested Virtualization | Exposición de capacidades de virtualización al guest. |

### VMware Network Modes

| Network Mode | Description |
|---|---|
| Bridged | Conecta la VM directamente a la red física. |
| NAT | Comparte la conectividad externa del host. |
| Host-Only | Establece una red privada entre host y VM. |

### Virtualization Extensions

| Technology | Description |
|---|---|
| Intel VT-x | Virtualización por hardware Intel. |
| Intel EPT | Asistencia de hardware para memoria virtualizada. |
| AMD-V | Virtualización por hardware AMD. |
| AMD RVI | Asistencia de hardware para memoria virtualizada. |
| KVM | Aceleración de virtualización en Linux. |

### GNS3 VM Configuration

| Parameter | Description |
|---|---|
| Enable GNS3 VM | Habilita la integración con la VM. |
| Virtualization Engine | Selecciona el hipervisor. |
| VM Name | Identifica la máquina virtual importada. |
| vCPU | Procesadores virtuales asignados. |
| RAM | Memoria asignada a la máquina virtual. |
| Server Status | Estado de comunicación con el servidor. |

---

## 🔬 Examples

### Example 01 - Download GNS3 VM

Acceder al portal oficial de GNS3.

Seleccionar la versión de GNS3 VM compatible
con VMware Workstation.

Verificar que la versión corresponda con la
versión instalada de GNS3 GUI.

Formato de referencia:

```text
GNS3.VM.VMware.Workstation.<version>.zip
```

### Example 02 - Extract Virtual Appliance

Localizar el archivo comprimido descargado
y extraer su contenido.

```text
GNS3.VM.VMware.Workstation.<version>.zip
                         |
                      Extract
                         |
                    GNS3 VM.ova
```

El formato OVA permite distribuir e importar
máquinas virtuales preconfiguradas.

### Example 03 - Verify File Integrity

Calcular el hash SHA256 del archivo descargado.

```powershell
Get-FileHash -Path "<gns3-vm-archive>" -Algorithm SHA256
```

Comparar el resultado con el hash publicado
por el proveedor, cuando esté disponible.

El cálculo del hash por sí solo no garantiza
la autenticidad del archivo.

### Example 04 - Import GNS3 VM

Abrir VMware Workstation.

Seleccionar la opción:

```text
File
  |
  +-- Open
       |
       +-- GNS3 VM.ova
```

Seleccionar el archivo OVA previamente extraído.

Definir el nombre de la máquina virtual:

```text
GNS3 VM
```

Seleccionar la ubicación de almacenamiento
y ejecutar el proceso de importación.

### Example 05 - Verify Virtual Machine Import

Comprobar que GNS3 VM aparezca en el inventario
de VMware Workstation.

```text
VMware Workstation
        |
        +-- My Computer
                |
                +-- GNS3 VM
```

Verificar que no existan errores durante
el proceso de importación.

### Example 06 - Review Virtual Hardware

Acceder a la configuración de la máquina virtual.

```text
GNS3 VM
  |
  +-- Edit virtual machine settings
       |
       +-- Memory
       +-- Processors
       +-- Hard Disk
       +-- Network Adapter
       +-- Network Adapter 2
```

Revisar los recursos asignados inicialmente
por el appliance.

Conservar la configuración predeterminada
cuando no sea necesario modificarla.

La asignación de recursos dependerá de las
capacidades físicas del equipo anfitrión.

### Example 07 - Configure Nested Virtualization

Con la máquina virtual apagada, acceder a
la configuración de procesadores.

```text
Virtual Machine Settings
          |
      Processors
          |
  Virtualization Engine
          |
  Virtualize Intel VT-x/EPT
       or AMD-V/RVI
```

Habilitar esta opción cuando sea compatible
con el equipo y necesaria para utilizar KVM.

La disponibilidad de esta característica
depende del procesador, firmware, hipervisor
y configuración de seguridad del sistema anfitrión.

### Example 08 - Verify Virtual Network Adapters

Identificar los adaptadores de red virtuales
configurados en VMware Workstation.

Arquitectura de referencia:

```text
             WINDOWS HOST
                   |
         VMware Virtual Networks
                   |
       +-----------+-----------+
       |                       |
   Host-Only                  NAT
       |                       |
       +-------- GNS3 VM ------+
                               |
                        External Network
```

Host-Only proporciona comunicación privada
entre el host y la máquina virtual.

NAT permite la comunicación con redes externas
mediante el sistema anfitrión.

Registrar la configuración real del appliance
sin modificar innecesariamente sus adaptadores.

### Example 09 - Integrate GNS3 GUI

Abrir GNS3 GUI y acceder a las preferencias.

```text
Edit
  |
  +-- Preferences
       |
       +-- GNS3 VM
```

Habilitar la integración con GNS3 VM.

| Parameter | Configuration |
|---|---|
| Enable GNS3 VM | Enabled |
| Virtualization Engine | VMware Workstation |
| VM Name | GNS3 VM |
| vCPU | According to available resources |
| RAM | According to available resources |

Aplicar los cambios realizados.

Los nombres y ubicación de las opciones
pueden variar según la versión instalada.

### Example 10 - Start GNS3 VM

Iniciar GNS3 VM mediante la integración
configurada en GNS3 GUI.

Esperar a que finalice el proceso de arranque.

Verificar la información disponible en la
pantalla principal de GNS3 VM:

- GNS3 VM version.
- IP address.
- Server status.
- CPU resources.
- Memory resources.
- KVM support.

### Example 11 - Access GNS3 VM Shell

Acceder a la opción Shell desde el menú
de administración de GNS3 VM, cuando esté
disponible.

Ejecutar los siguientes comandos:

```bash
hostname
uname -a
lscpu
free -h
lsblk
df -h
```

Estos comandos permiten identificar las
características del sistema operativo,
procesador, memoria y almacenamiento.

### Example 12 - Verify Network Configuration

Desde la terminal de GNS3 VM ejecutar:

```bash
ip -br address
ip route
```

Identificar:

- Network interfaces.
- IP addresses.
- Interface status.
- Default gateway.
- Routing table.

Desde Windows ejecutar:

```powershell
Get-NetAdapter
ipconfig /all
```

Comparar la información del sistema anfitrión
con la configuración de GNS3 VM.

### Example 13 - Verify Host-to-VM Connectivity

Identificar la dirección IP real de GNS3 VM.

Desde PowerShell ejecutar:

```powershell
ping <gns3-vm-ip>
```

Verificar la comunicación entre Windows
y GNS3 VM.

Si ICMP no responde, revisar la configuración
de red y las políticas de firewall antes de
concluir que el servidor no está disponible.

### Example 14 - Verify Virtualization Support

Desde la terminal de GNS3 VM ejecutar:

```bash
lscpu
```

Identificar las características de virtualización
disponibles para el sistema operativo invitado.

```bash
grep -E 'vmx|svm' /proc/cpuinfo
```

Interpretación:

| Flag | Description |
|---|---|
| vmx | Extensiones de virtualización Intel. |
| svm | Extensiones de virtualización AMD. |

Verificar los módulos de KVM:

```bash
lsmod | grep kvm
```

Comprobar la disponibilidad del dispositivo:

```bash
ls -l /dev/kvm
```

La presencia de /dev/kvm indica disponibilidad
de la interfaz KVM, pero no garantiza por sí sola
que todos los appliances puedan ejecutarse.

### Example 15 - Verify GNS3 Server

Desde la terminal de GNS3 VM ejecutar:

```bash
ss -lnt
```

Identificar los puertos TCP en estado de escucha.

Desde Windows comprobar el puerto correspondiente
a la configuración real de GNS3 Server.

```powershell
Test-NetConnection -ComputerName <gns3-vm-ip> -Port <port>
```

Resultado esperado:

```text
TcpTestSucceeded : True
```

Este resultado representa una prueba exitosa
de conectividad TCP, no una validación completa
del funcionamiento de la aplicación.

### Example 16 - Verify GNS3 Integration

Acceder a GNS3 GUI.

Identificar el panel de servidores y comprobar
que GNS3 VM aparezca disponible.

Verificar:

- GNS3 VM detected.
- Server connected.
- Virtual machine running.
- Compatible software versions.
- Available CPU and memory resources.

### Example 17 - Environment Validation

| Validation | Status |
|---|---|
| GNS3 VM downloaded | Completed |
| OVA extracted | Pending |
| Virtual machine imported | Pending |
| Virtual hardware verified | Pending |
| Network adapters verified | Pending |
| Nested virtualization verified | Pending |
| GNS3 VM running | Pending |
| Linux environment verified | Pending |
| Host-to-VM connectivity verified | Pending |
| KVM support verified | Pending |
| GNS3 Server connectivity verified | Pending |
| GNS3 GUI integration verified | Pending |

### Example 18 - Troubleshooting

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| OVA import failed | Archivo incompleto o incompatible. | Verificar descarga y versión. |
| GNS3 VM not detected | VM no registrada en VMware. | Verificar importación y nombre. |
| Virtual machine startup failed | Recursos insuficientes. | Revisar CPU, RAM y almacenamiento. |
| IP address unavailable | Problemas de red virtual. | Revisar adaptadores y DHCP. |
| KVM unavailable | Virtualización anidada no disponible. | Revisar BIOS/UEFI y compatibilidad. |
| Server connection failed | Servicio o red no disponible. | Verificar IP, puerto y estado. |
| Version mismatch | Versiones diferentes de GNS3. | Utilizar versiones compatibles. |
| High resource utilization | Asignación excesiva de recursos. | Revisar consumo de CPU y RAM. |

No deshabilitar controles de seguridad del
sistema anfitrión sin evaluar previamente
su impacto.

---

## Evidence

### 01 - GNS3 VM Download

![GNS3 VM Download](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/01-gns3-vm-download.png)

### 02 - GNS3 VM Extracted Files

![Extracted Files](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/02-gns3-vm-extracted-files.png)

### 03 - VMware OVA Selection

![OVA Selection](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/03-vmware-ova-selection.png)

### 04 - VMware VM Import

![VM Import](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/04-vmware-vm-import.png)

### 05 - Virtual Machine Imported

![VM Imported](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/05-vmware-vm-imported.png)

### 06 - Virtual Memory Configuration

![Virtual Memory](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/06-vmware-memory-configuration.png)

### 07 - Virtual Processor Configuration

![Virtual Processors](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/07-vmware-processor-configuration.png)

### 08 - Nested Virtualization

![Nested Virtualization](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/08-vmware-nested-virtualization.png)

### 09 - Virtual Network Adapters

![Network Adapters](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/09-vmware-network-adapters.png)

### 10 - GNS3 VM Preferences

![GNS3 VM Preferences](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/10-gns3-vm-preferences.png)

### 11 - GNS3 VM Startup

![GNS3 VM Startup](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/11-gns3-vm-startup.png)

### 12 - GNS3 VM System Information

![System Information](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/12-gns3-vm-system-information.png)

### 13 - Linux Hardware Information

![Hardware Information](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/13-linux-hardware-information.png)

### 14 - Linux Network Configuration

![Network Configuration](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/14-linux-network-configuration.png)

### 15 - Host-to-VM Connectivity

![Host Connectivity](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/15-ping-gns3-vm-connectivity.png)

### 16 - KVM Support Verification

![KVM Support](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/16-kvm-support-verification.png)

### 17 - GNS3 Server Connectivity

![Server Connectivity](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/17-gns3-server-connectivity.png)

### 18 - GNS3 VM Integration

![GNS3 Integration](../../../assets/ccna-200-301/lab-02-gns3-vm-installation/18-gns3-vm-integration.png)

---

## 🧾 Conclusion

La implementación de GNS3 VM mediante VMware
Workstation proporciona una infraestructura
virtualizada para el desarrollo de laboratorios
de redes y la ejecución de appliances compatibles.

Este laboratorio aborda conocimientos relacionados
con infraestructura, virtualización, administración
de sistemas Linux y conectividad de redes.

### Knowledge Acquired

- Client-Server Architecture.
- Virtual Infrastructure.
- OVA Appliance Deployment.
- Virtual Hardware Configuration.
- Nested Virtualization.
- QEMU and KVM.
- Linux System Administration.
- Virtual Network Adapters.
- NAT and Host-Only Networking.
- Network Connectivity Validation.
- Infrastructure Troubleshooting.

### Expected Result

Disponer de una instancia de GNS3 VM operativa,
integrada correctamente con GNS3 GUI y preparada
para la incorporación de dispositivos virtuales.
