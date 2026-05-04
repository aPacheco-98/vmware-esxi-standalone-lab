# 01 - Instalación de VMware ESXi

## Objetivo

Instalar dos hosts VMware ESXi 8.0 en un entorno de laboratorio basado en VMware Workstation, utilizando virtualización anidada.

El objetivo de esta fase es disponer de dos hosts de virtualización independientes para practicar administración básica de infraestructura VMware en modo standalone.

Este laboratorio se ha planteado sin vCenter Server debido a las restricciones actuales de descarga y licenciamiento asociadas al portal de Broadcom. Aun así, permite trabajar competencias fundamentales de administración de hosts ESXi, redes virtuales, datastores, máquinas virtuales y troubleshooting.


## Arquitectura inicial

```text
HOST FÍSICO
└── VMware Workstation
    ├── ESXi-01
    └── ESXi-02
```

## Versiones utilizadas

| Componente             | Versión                  |
| ---------------------- | ------------------------ |
| Hipervisor             | VMware ESXi 8.0.0        |
| Entorno base           | VMware Workstation       |
| Tipo de laboratorio    | Virtualización anidada   |
| Modo de administración | ESXi standalone          |
| vCenter Server         | No incluido en esta fase |

## Recursos asignados a cada host ESXi

| Recurso           | Valor           |
| ----------------- | --------------- |
| CPU               | 6 vCPU          |
| Memoria RAM       | 12 GB           |
| Disco             | 142 GB          |
| Adaptador de red  | NAT / VMnet8    |
| Sistema instalado | VMware ESXi 8.0 |


## Requisitos previos

Para ejecutar VMware ESXi dentro de VMware Workstation fue necesario habilitar la virtualización anidada.

En la configuración de la máquina virtual se activó la opción:
```text
Virtualize Intel VT-x/EPT or AMD-V/RVI
```
También fue necesario comprobar que la virtualización estuviera habilitada en BIOS/UEFI.

Además, en Windows fue necesario desactivar la característica Integridad de memoria, ya que impedía a VMware Workstation exponer correctamente las instrucciones de virtualización al sistema ESXi invitado.

## Instalación de ESXi-01

El proceso de instalación se realizó desde la ISO oficial de VMware ESXi 8.0.

Pasos realizados:

1. Creación de una nueva máquina virtual en VMware Workstation.
2. Asignación de CPU, memoria RAM, disco y adaptador de red.
3. Activación de virtualización anidada.
4. Arranque desde la ISO de VMware ESXi 8.0.
5. Inicio del instalador de ESXi.
6. Aceptación del acuerdo de licencia.
7. Selección del disco virtual como destino de instalación.
8. Selección del layout de teclado disponible.
9. Configuración de contraseña para el usuario root.
10. Instalación del sistema.
11. Retirada de la ISO tras finalizar la instalación.
12. Reinicio del host ESXi desde el disco virtual.

## Clonado de ESXi-02

Una vez instalado ESXi-01, se creó ESXi-02 mediante clonación desde VMware Workstation.

Se utilizó la opción:

Clon completo / Full Clone

No se utilizó clon vinculado, ya que este depende de la máquina virtual original. Para un laboratorio técnico más limpio y mantenible, cada host ESXi debe funcionar como una máquina virtual independiente.

## Motivo para usar clon completo

El clon completo permite:

- Evitar dependencia con la máquina original.
- Disponer de dos hosts independientes.
- Reducir problemas posteriores si se modifica o elimina ESXi-01.
- Simular mejor un entorno con dos hosts ESXi separados.
- Trabajar de forma más profesional dentro del laboratorio.

## Resultado de la instalación

Tras finalizar la instalación y el clonado, ambos hosts ESXi arrancaron correctamente y mostraron la consola DCUI de VMware ESXi.

| Host    | Estado                  |
| ------- | ----------------------- |
| ESXi-01 | Instalado correctamente |
| ESXi-02 | Instalado correctamente |

## Estado final de esta fase

Al finalizar esta fase, el laboratorio dispone de dos hosts VMware ESXi 8.0 instalados correctamente sobre VMware Workstation.

Todavía no se ha creado ninguna máquina virtual dentro de ESXi. Esta fase se centra únicamente en preparar la base del laboratorio.

## Capturas

## Capturas

![Instalación ESXi-01](../screenshots/esxi-01/01-esxi-01-instalacion.png)

![Selección de disco ESXi-01](../screenshots/esxi-01/01-esxi-02-instalacion.png)

![Configuración ESXi-01](../screenshots/esxi-01/01-esxi-03-instalacion.png)

![Instalación completada ESXi-01](../screenshots/esxi-01/01-esxi-04-instalacion.png)

![Arranque ESXi-01](../screenshots/esxi-01/01-esxi-05-instalacion.png)

![Panel web ESXi-01](../screenshots/esxi-01/01-esxi-06-instalacion.png)

![Configuración de ESXi-01](../screenshots/esxi-01/01-esxi-01-configuracion.png)

## Conclusión

La instalación de los dos hosts ESXi se completó correctamente. Esta fase deja preparada la base del laboratorio para continuar con la configuración de red, la creación de port groups, la gestión de datastores y el despliegue de máquinas virtuales.