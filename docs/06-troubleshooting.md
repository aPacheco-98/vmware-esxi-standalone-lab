# 06 - Troubleshooting del laboratorio

## Objetivo

Documentar las incidencias reales encontradas durante el despliegue del laboratorio VMware ESXi y las soluciones aplicadas.

Este apartado refleja la capacidad de diagnóstico, análisis de causa y resolución de problemas en un entorno técnico de virtualización.

---

## Incidencia 1 - Error de virtualización Intel VT-x/EPT

### Problema

Al iniciar la máquina virtual de ESXi en VMware Workstation apareció el siguiente mensaje:

```text
Intel VT-x/EPT virtualizado no se admite en esta plataforma.
```

## Causa

VMware Workstation no podía exponer las instrucciones de virtualización al sistema ESXi invitado.

La causa principal fue que Windows mantenía activa la seguridad basada en virtualización mediante la opción:

Integridad de memoria

Esta característica utiliza virtualización a nivel de Windows y puede impedir que VMware Workstation entregue correctamente VT-x/EPT a máquinas virtuales anidadas.

## Solución aplicada

Se desactivó la característica desde la siguiente ruta:

Seguridad de Windows → Seguridad del dispositivo → Aislamiento del núcleo → Integridad de memoria

También se verificó que Hyper-V no estuviera activo mediante PowerShell con permisos de administrador:

bcdedit /set hypervisorlaunchtype off
dism.exe /Online /Disable-Feature:Microsoft-Hyper-V-All

Después se reinició el equipo físico.

## Resultado

Tras reiniciar el equipo, ESXi pudo arrancar correctamente con virtualización anidada.

## Evidencia

## Incidencia 2 - Hypervisor detectado en Windows
## Problema

Después de desactivar Hyper-V, Windows seguía indicando que había un hipervisor activo.

Comando utilizado:

systeminfo | findstr /i "hyper-v"

Resultado observado:

Se detectó un hipervisor. No se mostrarán las características necesarias para Hyper-V.
Causa

Aunque Hyper-V estuviera desactivado, Windows podía seguir utilizando componentes de virtualización como:

Virtual Machine Platform.
Windows Hypervisor Platform.
Windows Subsystem for Linux 2.
Seguridad basada en virtualización.
Integridad de memoria.

En este caso, la causa principal fue la opción Integridad de memoria.

##  Solución aplicada

Se desactivó Integridad de memoria desde Seguridad de Windows:

Seguridad de Windows → Seguridad del dispositivo → Aislamiento del núcleo → Integridad de memoria

Después se reinició el equipo físico.

## Resultado

VMware Workstation pudo utilizar correctamente la virtualización por hardware y ESXi arrancó sin mostrar el error de VT-x/EPT.

## Evidencia

##  Incidencia 3 - DHCP lookup failed
## Problema

Tras instalar ESXi, el host no obtenía dirección IPv4 automáticamente y mostraba el siguiente aviso:

DHCP lookup failed

El host no tenía una dirección IPv4 válida y no era accesible desde el navegador del equipo físico.

Causa

La red configurada en VMware Workstation no estaba entregando una dirección IP válida mediante DHCP al host ESXi, o el host no estaba utilizando la red esperada.

##  Diagnóstico

En Windows se ejecutó:

ipconfig

Se identificó la red NAT de VMware Workstation:

VMnet8 → 192.168.2.0/24

También se identificó que la puerta de enlace correcta de la red NAT era:

192.168.2.2
##  Solución aplicada

Se configuró direccionamiento IPv4 estático desde la consola DCUI de ESXi.

Configuración aplicada a ESXi-01:

IP Address: 192.168.2.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.2
Primary DNS: 8.8.8.8
Hostname: esxi-01.lab.local

Configuración aplicada a ESXi-02:

IP Address: 192.168.2.11
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.2
Primary DNS: 8.8.8.8
Hostname: esxi-02.lab.local
## resultado

Los hosts ESXi quedaron accesibles mediante IP estática:

ESXi-01 → 192.168.2.10
ESXi-02 → 192.168.2.11
## Evidencia

## Incidencia 4 - Network unreachable al configurar IPv4
## problema

Al aplicar configuración IPv4 manual en ESXi apareció el siguiente mensaje:

Setting ip/ipv6 configuration failed: Unable to Set: Network unreachable
Causa

Se había configurado una puerta de enlace que no pertenecía a la red utilizada por el adaptador NAT de VMware Workstation.

El host ESXi intentaba utilizar una gateway de una red incorrecta, por lo que no podía aplicar correctamente la configuración.

## Diagnóstico

Se revisó la configuración IP del equipo físico mediante:

ipconfig

Se comprobó que el adaptador VMnet8 utilizaba la red:

192.168.2.0/24

y que la puerta de enlace correcta para las máquinas virtuales en NAT era:

192.168.2.2
## Solución aplicada

Se corrigió la configuración del gateway de ESXi a:

192.168.2.2

También se asignaron direcciones IP dentro de la red correcta:

ESXi-01 → 192.168.2.10
ESXi-02 → 192.168.2.11
## Resultado

La configuración de red se aplicó correctamente y ambos hosts quedaron accesibles desde el equipo físico.

## Evidencia

## Solución aplicadIncidencia 5 - Acceso inicial solo por hostname
## problema

Después de configurar el hostname, ESXi mostraba acceso mediante:

https://esxi-01/

pero no mostraba inicialmente una dirección IPv4 funcional.

## causa

La configuración IP no estaba correctamente aplicada o el host no había recibido una dirección IPv4 válida.

## Solución aplicada

Se configuró manualmente la dirección IPv4 estática desde la consola DCUI.

Configuración final:

ESXi-01 → 192.168.2.10
ESXi-02 → 192.168.2.11
Resultado

ESXi-01 quedó accesible mediante:

https://192.168.2.10

ESXi-02 quedó accesible mediante:

https://192.168.2.11
## Evidencia

## Incidencia 6 - Restricciones para descargar vCenter Server
## Problema

Durante la planificación inicial del laboratorio se intentó descargar VMware vCenter Server Appliance para crear un entorno con vCenter, datacenter, cluster y gestión centralizada.

Sin embargo, en el portal de Broadcom no aparecía la descarga de vCenter Server con la cuenta utilizada.

# Causa

Tras la migración de VMware al portal de Broadcom, determinadas descargas requieren permisos, contrato, licencia o entitlement asociado a la cuenta.

El producto disponible gratuitamente era VMware vSphere Hypervisor, correspondiente a ESXi, pero no aparecía disponible la descarga de vCenter Server.

## Decisión Técnica

Se decidió reestructurar el proyecto como laboratorio VMware ESXi standalone.

El laboratorio queda centrado en:

Instalación de hosts ESXi.
Configuración de red.
Gestión mediante interfaz web.
Creación de redes virtuales.
Administración de máquinas virtuales.
Datastores.
Snapshots.
Clones.
Troubleshooting.
## Resultado

El proyecto sigue siendo válido para demostrar competencias de virtualización, aunque se deja vCenter Server como posible mejora futura.