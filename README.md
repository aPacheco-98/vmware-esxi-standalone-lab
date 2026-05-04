# Laboratorio VMware ESXi Standalone

## Descripción

Este proyecto documenta el despliegue de un laboratorio de virtualización basado en VMware ESXi 8.0 en modo standalone, ejecutado sobre VMware Workstation mediante virtualización anidada.

El objetivo principal es demostrar competencias prácticas en instalación, configuración y administración básica de hosts ESXi, gestión de red, creación de máquinas virtuales, uso de datastores, snapshots, clones y resolución de incidencias habituales en entornos de virtualización.

## Arquitectura del laboratorio

```mermaid
flowchart TD
    PC["Equipo físico<br/>VMware Workstation"]
    
    PC --> VMNET8["Red NAT VMnet8<br/>192.168.2.0/24"]
    
    VMNET8 --> ESXI01["ESXi-01<br/>192.168.2.10<br/>esxi-01.lab.local"]
    VMNET8 --> ESXI02["ESXi-02<br/>192.168.2.11<br/>esxi-02.lab.local"]
    
    ESXI01 --> VSW1["vSwitch0"]
    ESXI02 --> VSW2["vSwitch0"]
    
    VSW1 --> MGMT1["Management Network"]
    VSW1 --> VMNET1["VM Network"]
    VSW1 --> SERVERS1["PG-SERVERS"]
    VSW1 --> CLIENTS1["PG-CLIENTS"]
    
    VSW2 --> MGMT2["Management Network"]
    VSW2 --> VMNET2["VM Network"]
    VSW2 --> SERVERS2["PG-SERVERS"]
    VSW2 --> CLIENTS2["PG-CLIENTS"]
    
    SERVERS1 --> SRVLINUX["SRV-LINUX-01<br/>Ubuntu Server 24.04<br/>IP DHCP 192.168.2.132/24"]
```

## Alcance del laboratorio

El laboratorio se centra en la administración de hosts ESXi independientes, sin vCenter Server, debido a las restricciones actuales de descarga y licenciamiento del portal de Broadcom para VMware vCenter Server.

A pesar de ello, el entorno permite trabajar competencias fundamentales de virtualización aplicables a entornos reales de administración de sistemas.

## Infraestructura desplegada

| Elemento | Rol | IP | Hostname |
|---|---|---|---|
| ESXi-01 | Host de virtualización principal | 192.168.2.10 | esxi-01.lab.local |
| ESXi-02 | Host de virtualización secundario | 192.168.2.11 | esxi-02.lab.local |

## Tecnologías utilizadas

- VMware Workstation
- VMware ESXi 8.0
- Virtualización anidada
- Red NAT de VMware Workstation
- VMFS Datastore
- vSwitch
- Port Groups
- Máquinas virtuales
- Snapshots
- Clones
## Documentación

- [01 - Instalación de ESXi](docs/01-instalacion-esxi.md)
- [02 - Configuración de red](docs/02-configuracion-red.md)
- [03 - Redes virtuales](docs/03-redes-virtuales.md)
- [04 - Máquinas virtuales](docs/04-maquinas-virtuales.md)
- [05 - Snapshots y clones](docs/05-snapshots-clones.md)
- [06 - Troubleshooting](docs/06-troubleshooting.md)
- [07 - Conclusiones](docs/07-conclusiones.md)

## Objetivos técnicos

- Instalar y configurar dos hosts VMware ESXi.
- Asignar direccionamiento IP estático a los hosts.
- Configurar hostname y DNS.
- Validar acceso web a los hosts ESXi.
- Crear redes virtuales mediante vSwitch y Port Groups.
- Crear y administrar máquinas virtuales.
- Realizar snapshots y clones.
- Documentar incidencias reales de despliegue y troubleshooting.

## Estado del proyecto

- [x] Instalación de ESXi-01
- [x] Instalación de ESXi-02
- [x] Configuración IP estática
- [x] Configuración de hostname
- [x] Configuración DNS
- [x] Creación de redes virtuales
- [x] Creación de primera máquina virtual
- [x] Snapshots y restauración
- [x] Troubleshooting documentado
- [x] Conclusiones finales