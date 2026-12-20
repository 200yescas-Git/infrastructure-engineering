# Lab 01 - GNS3 Installation

## Objective

Instalar, configurar e integrar GNS3 GUI y GNS3 VM
mediante VMware Workstation, estableciendo un entorno
virtualizado para el diseño, simulación y emulación
de infraestructuras de red.

Este laboratorio tiene como objetivos específicos:

- Instalar GNS3 GUI en Windows.
- Identificar los componentes de GNS3.
- Descargar GNS3 VM para VMware Workstation.
- Importar la máquina virtual mediante formato OVA.
- Configurar la integración entre GNS3 GUI y GNS3 VM.
- Comprender la arquitectura cliente-servidor.
- Validar el funcionamiento del entorno virtualizado.
- Preparar la plataforma para futuros laboratorios
  de Cisco CCNA 200-301.

---

## Environment

### Software Environment

| Component | Description |
|---|---|
| Host Operating System | Microsoft Windows |
| Architecture | x86-64 (por confirmar) |
| Hypervisor | VMware Workstation |
| Application | GNS3 GUI |
| Virtual Appliance | GNS3 VM |
| Virtual Appliance Format | OVA |
| Virtualization Type | Type 2 Hypervisor |
| Network Architecture | Client-Server |
| Network Technology | Simulation and Emulation |
| Learning Path | Cisco CCNA 200-301 |
| Environment Type | Personal Laboratory |

### Software Versions

| Software | Version |
|---|---|
| Windows | Pending |
| VMware Workstation | Pending |
| GNS3 GUI | Pending |
| GNS3 VM | Pending |

### Hardware Resources

| Resource | Specification |
|---|---|
| Processor | Pending |
| Physical Memory | Pending |
| Available Storage | Pending |
| Hardware Virtualization | Pending validation |
| GNS3 VM vCPU | Pending |
| GNS3 VM RAM | Pending |

### Official Download Sources

| Resource | Official Repository |
|---|---|
| GNS3 Official Website | https://www.gns3.com/ |
| GNS3 GUI Download | https://www.gns3.com/software/download |
| GNS3 VM Download | https://www.gns3.com/software/download-vm |
| GNS3 GUI Repository | https://github.com/GNS3/gns3-gui |
| GNS3 Server Repository | https://github.com/GNS3/gns3-server |
| GNS3 VM Repository | https://github.com/GNS3/gns3-vm |
| GNS3 Official Releases | https://github.com/GNS3/gns3-gui/releases |
| GNS3 Documentation | https://docs.gns3.com/ |
| GNS3 Appliance Registry | https://github.com/GNS3/gns3-registry |
| VMware Support Portal | https://support.broadcom.com/ |

El repositorio GNS3 VM contiene recursos para el
desarrollo de la máquina virtual. Las imágenes
preconfiguradas se descargan desde el portal oficial
de GNS3 o desde GNS3 Official Releases.

### Architecture

El entorno utiliza una arquitectura cliente-servidor,
donde GNS3 GUI proporciona la interfaz de administración
y GNS3 VM ejecuta las cargas de trabajo virtualizadas
que le sean asignadas.

```text
                 PHYSICAL HOST
                Microsoft Windows
                       |
          +------------+------------+
          |                         |
      GNS3 GUI              VMware Workstation
          |                         |
          |                     GNS3 VM
          |                         |
          +------ Communication ----+
                                    |
                               GNS3 Server
                                    |
                      +-------------+-------------+
                      |             |             |
                     QEMU        Dynamips        VPCS
                      |             |             |
                   Virtual       Emulated       Virtual
                   Devices       Devices         PCs
```

### Architecture Components

- **GNS3 GUI:** interfaz gráfica utilizada para
  diseñar, configurar y administrar topologías.

- **GNS3 Server:** componente encargado de gestionar
  los dispositivos, proyectos y procesos de emulación.

- **GNS3 VM:** máquina virtual preconfigurada que
  proporciona un entorno Linux para ejecutar
  dispositivos y appliances virtuales.

- **VMware Workstation:** hipervisor de tipo 2
  encargado de ejecutar la máquina virtual GNS3 VM.

- **QEMU:** tecnología de virtualización y emulación
  utilizada por diferentes appliances de red.

- **Dynamips:** emulador utilizado para ejecutar
  determinadas plataformas clásicas de Cisco IOS.

- **VPCS:** herramienta ligera que permite representar
  equipos finales y realizar pruebas de conectividad.

---

## Commands Used

La instalación principal se realiza mediante una
interfaz gráfica. Los siguientes comandos de
PowerShell se pueden utilizar para validar el entorno.

| Command | Description |
|---|---|
| systeminfo | Consultar información general del sistema. |
| Get-ComputerInfo | Obtener información del equipo. |
| Get-NetAdapter | Identificar interfaces de red. |
| ipconfig /all | Consultar la configuración IP. |
| Get-FileHash | Calcular el hash de los archivos descargados. |
| Test-NetConnection | Verificar conectividad TCP/IP. |
| ping | Comprobar conectividad mediante ICMP. |

---

## Syntax

### System Information

```powershell
systeminfo
```

### Hardware Information

```powershell
Get-ComputerInfo
```

### Network Interfaces

```powershell
Get-NetAdapter
```

### IP Configuration

```powershell
ipconfig /all
```

### File Integrity

```powershell
Get-FileHash -Path "<installer-path>" -Algorithm SHA256
```

### Network Connectivity

```powershell
ping <gns3-vm-ip-address>
```

### TCP Connectivity

```powershell
Test-NetConnection -ComputerName <ip-address> -Port <port>
```

Los valores entre signos de menor y mayor deben
reemplazarse por los correspondientes al entorno real.

---

## Main Options

### GNS3 Installation Components

| Component | Function |
|---|---|
| GNS3 GUI | Administración gráfica de topologías. |
| GNS3 Server | Gestión de dispositivos virtuales. |
| Dynamips | Emulación de plataformas Cisco compatibles. |
| VPCS | Simulación de equipos finales. |
| Wireshark | Captura y análisis de paquetes. |
| Npcap | Captura de tráfico de red en Windows. |
| Console Client | Acceso a las consolas de dispositivos. |
| QEMU | Ejecución de appliances virtualizados. |

La disponibilidad de estos componentes puede variar
según la versión y las opciones del instalador.

### GNS3 Server Options

| Option | Description |
|---|---|
| Local Server | Ejecución de dispositivos compatibles en el host. |
| Local GNS3 VM | Ejecución mediante una máquina virtual local. |
| Remote Server | Ejecución mediante un servidor remoto. |

Para este laboratorio se utilizará Local GNS3 VM
mediante VMware Workstation.

### VMware Workstation Options

| Option | Description |
|---|---|
| Virtual Processors | Recursos de procesamiento asignados a la VM. |
| Virtual Memory | Memoria RAM asignada a la VM. |
| Virtual Disk | Almacenamiento de la máquina virtual. |
| NAT | Conectividad externa mediante el host. |
| Host-Only | Comunicación privada entre host y VM. |
| Nested Virtualization | Virtualización dentro de la máquina virtual. |

---

## Examples

### Example 01 - Download GNS3 GUI

Acceder al portal oficial de GNS3 o a su repositorio
de versiones publicadas en GitHub.

Seleccionar el instalador correspondiente a Windows.

Formato de referencia:

```text
GNS3-<version>-all-in-one-regular.exe
```

Se recomienda utilizar una versión estable.

### Example 02 - Download GNS3 VM

Acceder a la sección oficial de descarga de GNS3 VM.

Seleccionar específicamente la edición compatible
con VMware Workstation.

Formato de referencia:

```text
GNS3.VM.VMware.Workstation.<version>.zip
```

La versión de GNS3 VM debe coincidir con la versión
de GNS3 GUI.

No utilizar la edición correspondiente a VirtualBox,
Hyper-V o VMware ESXi.

### Example 03 - Validate Downloaded Files

Identificar los archivos descargados y comprobar
sus nombres, extensiones y versiones.

Opcionalmente, calcular su hash SHA256:

```powershell
Get-FileHash -Path "<gns3-installer>" -Algorithm SHA256
Get-FileHash -Path "<gns3-vm-archive>" -Algorithm SHA256
```

Comparar los resultados con los hashes oficiales
cuando estos se encuentren disponibles.

### Example 04 - Install GNS3 GUI

1. Ejecutar el instalador de GNS3.
2. Revisar los términos de licencia.
3. Seleccionar los componentes necesarios.
4. Definir el directorio de instalación.
5. Instalar las dependencias seleccionadas.
6. Completar el asistente de instalación.

Directorio de instalación habitual:

```text
C:\Program Files\GNS3
```

### Example 05 - Extract GNS3 VM

Localizar el archivo comprimido correspondiente
a GNS3 VM para VMware Workstation.

Extraer su contenido e identificar el archivo OVA.

```text
GNS3.VM.VMware.Workstation.<version>.zip
                         |
                      Extract
                         |
                    GNS3 VM.ova
```

OVA es un formato de distribución de appliances
virtuales que permite importar una máquina virtual
preconfigurada.

### Example 06 - Import GNS3 VM

Abrir VMware Workstation y seleccionar:

```text
File
  |
  +-- Open
       |
       +-- GNS3 VM.ova
```

Procedimiento:

1. Seleccionar el archivo OVA.
2. Establecer el nombre GNS3 VM.
3. Seleccionar la ubicación de almacenamiento.
4. Ejecutar el proceso de importación.
5. Verificar que la máquina virtual aparezca
   en el inventario de VMware Workstation.

### Example 07 - Configure Virtual Hardware

Acceder a la configuración de GNS3 VM:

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

Revisar los recursos asignados y conservar inicialmente
la configuración de red proporcionada por el appliance.

La asignación de CPU y memoria debe considerar los
recursos físicos disponibles y los dispositivos
que se ejecutarán en los laboratorios.

### Example 08 - Verify Nested Virtualization

Verificar que el procesador y el equipo permitan
virtualización por hardware.

Cuando sea compatible y necesario, revisar la opción:

```text
Virtualize Intel VT-x/EPT or AMD-V/RVI
```

Esta característica permite que determinadas cargas
virtualizadas se ejecuten dentro de GNS3 VM mediante
aceleración por hardware.

Si no se encuentra disponible, revisar la configuración
del firmware y la compatibilidad del hipervisor.

### Example 09 - Verify Virtual Network Adapters

Revisar los adaptadores virtuales de GNS3 VM.

```text
Microsoft Windows
       |
       +-- VMware Host-Only Network
       |           |
       |        GNS3 VM
       |           |
       +-- VMware NAT Network
                   |
                Internet
```

- Host-Only: comunicación privada entre el host
  y la máquina virtual.

- NAT: permite que la máquina virtual acceda a
  redes externas mediante el host.

Verificar la asignación real de los adaptadores
sin modificar innecesariamente la configuración
predeterminada.

### Example 10 - Integrate GNS3 GUI and GNS3 VM

Iniciar GNS3 GUI y acceder a las preferencias.

```text
Edit
  |
  +-- Preferences
       |
       +-- GNS3 VM
```

Configurar las opciones correspondientes:

| Parameter | Value |
|---|---|
| Enable GNS3 VM | Enabled |
| Virtualization Engine | VMware Workstation |
| VM Name | GNS3 VM |
| vCPU | According to available resources |
| RAM | According to available resources |

Aplicar los cambios y verificar que GNS3 pueda
identificar la máquina virtual importada.

Los nombres exactos de las opciones pueden variar
según la versión instalada.

### Example 11 - Start GNS3 VM

Iniciar GNS3 VM mediante GNS3 GUI o VMware Workstation,
según corresponda a la configuración.

Verificar:

- Estado de la máquina virtual.
- Dirección IP asignada.
- Versión de GNS3 Server.
- Disponibilidad de recursos.
- Estado de la aceleración por hardware.

### Example 12 - Validate Server Connectivity

Comprobar que GNS3 GUI pueda establecer comunicación
con GNS3 VM.

```powershell
ping <gns3-vm-ip-address>
```

Verificar el puerto configurado para el servicio:

```powershell
Test-NetConnection -ComputerName <gns3-vm-ip-address> -Port <port>
```

Revisar el estado del servidor desde el panel
de administración de GNS3.

### Example 13 - Create a Test Project

Crear un proyecto de prueba para comprobar el
funcionamiento del entorno.

```text
Project Name: gns3-environment-validation
```

Agregar dos dispositivos VPCS compatibles y
conectarlos mediante un switch Ethernet.

```text
+-------+       +--------+       +-------+
| PC-01 |-------| Switch |-------| PC-02 |
+-------+       +--------+       +-------+
```

### IP Addressing Table

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC-01 | 192.168.100.10 | 255.255.255.0 |
| PC-02 | 192.168.100.20 | 255.255.255.0 |

Configuración de PC-01:

```text
ip 192.168.100.10/24
```

Configuración de PC-02:

```text
ip 192.168.100.20/24
```

Prueba de conectividad desde PC-01:

```text
ping 192.168.100.20
```

Esta prueba utiliza direccionamiento ficticio dentro
de un laboratorio aislado.

### Example 14 - Environment Validation

| Validation | Status |
|---|---|
| GNS3 GUI downloaded | Completed |
| GNS3 VM downloaded | Completed |
| GNS3 GUI installed | Pending |
| GNS3 VM imported | Pending |
| Virtual hardware verified | Pending |
| Nested virtualization verified | Pending |
| Network adapters verified | Pending |
| GNS3 GUI and VM integrated | Pending |
| Server connectivity verified | Pending |
| Test project created | Pending |
| Device connectivity verified | Pending |

### Example 15 - Troubleshooting

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| GNS3 VM not detected | VM name or hypervisor configuration | Verify VMware and GNS3 preferences. |
| Server connection failed | Network or service configuration | Verify IP address and server status. |
| Version mismatch | Different GUI and VM versions | Install matching versions. |
| KVM unavailable | Nested virtualization unavailable | Verify firmware and hypervisor compatibility. |
| VM startup failed | Insufficient resources or compatibility | Review CPU, RAM and VMware logs. |
| Packet capture failed | Capture driver unavailable | Verify Npcap and Wireshark. |
| Device startup failed | Missing image or insufficient resources | Verify appliance requirements. |

---

## Evidence

### 01 - GNS3 GUI Download

![GNS3 GUI Download](../../../assets/ccna-200-301/lab-01-gns3-installation/01-gns3-gui-download.png)

### 02 - GNS3 VM Download

![GNS3 VM Download](../../../assets/ccna-200-301/lab-01-gns3-installation/02-gns3-vm-download.png)

### 03 - Downloaded Files

![Downloaded Files](../../../assets/ccna-200-301/lab-01-gns3-installation/03-gns3-downloaded-files.png)

### 04 - GNS3 Installer

![GNS3 Installer](../../../assets/ccna-200-301/lab-01-gns3-installation/04-gns3-installer-launch.png)

### 05 - Component Selection

![Component Selection](../../../assets/ccna-200-301/lab-01-gns3-installation/05-gns3-component-selection.png)

### 06 - Installation Process

![Installation Process](../../../assets/ccna-200-301/lab-01-gns3-installation/06-gns3-installation-process.png)

### 07 - Installation Completed

![Installation Completed](../../../assets/ccna-200-301/lab-01-gns3-installation/07-gns3-installation-completed.png)

### 08 - GNS3 VM Extraction

![GNS3 VM Extraction](../../../assets/ccna-200-301/lab-01-gns3-installation/08-gns3-vm-extraction.png)

### 09 - OVA Import

![OVA Import](../../../assets/ccna-200-301/lab-01-gns3-installation/09-vmware-ova-import.png)

### 10 - Virtual Machine Imported

![Virtual Machine Imported](../../../assets/ccna-200-301/lab-01-gns3-installation/10-vmware-vm-imported.png)

### 11 - Virtual Hardware Configuration

![Virtual Hardware Configuration](../../../assets/ccna-200-301/lab-01-gns3-installation/11-vmware-hardware-configuration.png)

### 12 - Nested Virtualization

![Nested Virtualization](../../../assets/ccna-200-301/lab-01-gns3-installation/12-vmware-nested-virtualization.png)

### 13 - Network Adapter Configuration

![Network Adapter Configuration](../../../assets/ccna-200-301/lab-01-gns3-installation/13-vmware-network-adapters.png)

### 14 - GNS3 VM Preferences

![GNS3 VM Preferences](../../../assets/ccna-200-301/lab-01-gns3-installation/14-gns3-vm-preferences.png)

### 15 - GNS3 VM Running

![GNS3 VM Running](../../../assets/ccna-200-301/lab-01-gns3-installation/15-gns3-vm-running.png)

### 16 - Server Connectivity

![Server Connectivity](../../../assets/ccna-200-301/lab-01-gns3-installation/16-gns3-server-connectivity.png)

### 17 - Test Network Topology

![Test Network Topology](../../../assets/ccna-200-301/lab-01-gns3-installation/17-gns3-test-topology.png)

### 18 - Connectivity Test

![Connectivity Test](../../../assets/ccna-200-301/lab-01-gns3-installation/18-vpcs-connectivity-test.png)

---

## Conclusion

Este laboratorio establece las bases técnicas para
la implementación de un entorno de simulación y
emulación de infraestructuras de red mediante GNS3
y VMware Workstation.

La integración de GNS3 GUI con GNS3 VM permitirá
administrar topologías y ejecutar dispositivos
virtualizados dentro de un entorno controlado.

Los principales conocimientos abordados son:

- Arquitectura cliente-servidor.
- Virtualización de infraestructura.
- Importación de appliances mediante OVA.
- Configuración de recursos virtuales.
- Virtualización anidada.
- Redes virtuales NAT y Host-Only.
- Integración de aplicaciones y máquinas virtuales.
- Validación de conectividad.
- Resolución de problemas técnicos.

Este entorno servirá como plataforma para el
desarrollo de futuros laboratorios relacionados
con Cisco CCNA 200-301.

El laboratorio se considerará completado cuando
se hayan validado los componentes, la integración
entre GNS3 GUI y GNS3 VM, y las pruebas de
conectividad correspondientes.

**Laboratory Status:** In Progress
