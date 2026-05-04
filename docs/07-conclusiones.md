# 07 - Conclusiones

## Objetivo del documento

Recoger las conclusiones finales del laboratorio VMware ESXi standalone, valorando el trabajo realizado, las competencias técnicas practicadas, las limitaciones encontradas y posibles mejoras futuras.

---

## Resumen del laboratorio

En este proyecto se ha desplegado un laboratorio de virtualización basado en VMware ESXi 8.0 en modo standalone, ejecutado sobre VMware Workstation mediante virtualización anidada.

El laboratorio se ha compuesto de dos hosts ESXi independientes:

| Host | IP | Hostname | Función |
|---|---|---|---|
| ESXi-01 | 192.168.2.10 | esxi-01.lab.local | Host principal |
| ESXi-02 | 192.168.2.11 | esxi-02.lab.local | Host secundario |

Sobre esta infraestructura se han trabajado tareas básicas de administración VMware, incluyendo instalación de hosts, configuración de red, creación de port groups, despliegue de máquinas virtuales, validación de conectividad, snapshots, restauración y troubleshooting.

---

## Resultados obtenidos

Durante el desarrollo del laboratorio se consiguieron los siguientes resultados:

- Instalación correcta de dos hosts VMware ESXi 8.0.
- Configuración de direccionamiento IP estático en ambos hosts.
- Configuración de hostname y DNS.
- Acceso web funcional a los dos hosts ESXi.
- Creación de port groups para separar de forma lógica servidores y clientes.
- Subida de ISO al datastore local.
- Creación de una máquina virtual Ubuntu Server.
- Instalación del sistema operativo invitado.
- Validación de red, conectividad IP y resolución DNS desde la VM.
- Creación de snapshot previo a cambios.
- Realización de cambios controlados dentro del sistema invitado.
- Restauración del snapshot y validación del rollback.
- Documentación de incidencias reales surgidas durante el despliegue.

---

## Competencias técnicas practicadas

El laboratorio ha permitido practicar competencias propias de administración de sistemas y virtualización:

- Instalación y configuración básica de VMware ESXi.
- Administración de hosts ESXi en modo standalone.
- Gestión de red de administración.
- Uso de VMware Workstation para virtualización anidada.
- Configuración de vSwitch y port groups.
- Gestión de datastore local.
- Creación y configuración de máquinas virtuales.
- Instalación de sistemas operativos invitados.
- Validación de conectividad desde sistemas Linux.
- Gestión de snapshots.
- Restauración de máquinas virtuales.
- Diagnóstico de errores de virtualización anidada.
- Resolución de problemas de red en entorno NAT.
- Documentación técnica en Markdown orientada a GitHub.

---

## Valor profesional del laboratorio

Aunque el laboratorio no utiliza vCenter Server, permite demostrar una base práctica sólida en administración VMware ESXi.

Este entorno resulta útil para un perfil junior de sistemas porque trabaja tareas habituales como:

- Preparar hosts de virtualización.
- Configurar redes virtuales.
- Crear máquinas virtuales.
- Gestionar recursos básicos.
- Resolver problemas de arranque y conectividad.
- Documentar procedimientos técnicos.
- Validar cambios mediante pruebas reales.

El valor principal del proyecto no está únicamente en instalar ESXi, sino en documentar el proceso completo, justificar decisiones técnicas y reflejar incidencias reales encontradas durante el despliegue.

---

## Limitaciones del laboratorio

El laboratorio presenta algunas limitaciones derivadas del entorno utilizado:

- No se ha utilizado vCenter Server.
- No se ha configurado cluster.
- No se ha implementado vMotion.
- No se ha configurado alta disponibilidad.
- No se ha utilizado almacenamiento compartido real.
- La red se ha desplegado sobre NAT de VMware Workstation.
- La separación mediante port groups es lógica, no una segmentación VLAN real.
- Los recursos disponibles dependen del equipo físico.

Estas limitaciones son normales en un laboratorio local y no invalidan el proyecto. Al contrario, ayudan a definir claramente el alcance real del entorno.

---

## Justificación de no incluir vCenter Server

Durante la planificación inicial se valoró incluir VMware vCenter Server Appliance para crear un entorno con datacenter, cluster y gestión centralizada.

Sin embargo, debido a las restricciones actuales del portal de Broadcom, la descarga de vCenter Server requiere permisos, licencia o entitlement asociado a la cuenta. Por este motivo, el laboratorio se reestructuró como entorno VMware ESXi standalone.

Esta decisión permitió continuar el proyecto de forma realista, aprovechando los recursos disponibles y centrando el trabajo en competencias básicas de administración ESXi.

vCenter Server queda planteado como una mejora futura del laboratorio.

---

## Posibles mejoras futuras

Como evolución del laboratorio, se podrían incorporar las siguientes mejoras:

- Despliegue de VMware vCenter Server Appliance.
- Creación de un datacenter y cluster.
- Configuración de vMotion.
- Configuración de almacenamiento compartido mediante iSCSI o NFS.
- Despliegue de un segundo datastore compartido.
- Configuración de VLANs reales.
- Integración con Active Directory.
- Creación de plantillas de máquinas virtuales.
- Automatización básica con PowerCLI.
- Monitorización de hosts y máquinas virtuales.
- Pruebas de backup y restauración de VMs.
- Hardening básico de ESXi.
- Documentación de buenas prácticas de seguridad.

---

## Conclusión final

El laboratorio VMware ESXi standalone se completó correctamente y permitió trabajar una base práctica de virtualización orientada a administración de sistemas.

A lo largo del proyecto se instalaron y configuraron dos hosts ESXi, se preparó la red de administración, se crearon port groups, se desplegó una máquina virtual Ubuntu Server, se validó su conectividad y se realizaron pruebas de snapshot y restauración.

Además, se documentaron incidencias reales como problemas con VT-x/EPT, Hyper-V, integridad de memoria, DHCP, gateway incorrecto y limitaciones de descarga de vCenter Server.

El resultado final es un proyecto técnico adecuado para GitHub y LinkedIn, orientado a demostrar conocimientos prácticos en VMware ESXi, troubleshooting y documentación técnica.