# 03 - Redes virtuales en VMware ESXi

## Objetivo

Configurar redes virtuales en los hosts VMware ESXi mediante el uso de vSwitch y port groups.

El objetivo de esta fase es preparar una estructura básica de red para futuras máquinas virtuales, separando de forma lógica los sistemas de tipo servidor y cliente dentro del laboratorio.

---

## Situación inicial

Tras la instalación de VMware ESXi, cada host dispone de una configuración de red básica creada automáticamente.

La estructura inicial incluye:

```text
vSwitch0
├── Management Network
└── VM Network
``` 

## Diseño de red propuesto

Para organizar mejor el laboratorio, se crean dos nuevos port groups en cada host ESXi:

PG-SERVERS
PG-CLIENTS

La estructura final queda de la siguiente forma:

vSwitch0
├── Management Network
├── VM Network
├── PG-SERVERS
└── PG-CLIENTS

## Port groups definidos

| Port Group         | Uso previsto                          | VLAN ID |
| ------------------ | ------------------------------------- | ------- |
| Management Network | Administración del host ESXi          | 0       |
| VM Network         | Red por defecto de máquinas virtuales | 0       |
| PG-SERVERS         | Máquinas virtuales de tipo servidor   | 0       |
| PG-CLIENTS         | Máquinas virtuales de tipo cliente    | 0       |

## Justificación técnica
El uso de port groups permite separar de forma lógica distintos tipos de tráfico o grupos de máquinas virtuales dentro de un mismo vSwitch.

En este laboratorio se crean port groups diferenciados para servidores y clientes con el objetivo de:

Organizar mejor las máquinas virtuales.
Preparar el entorno para futuras pruebas de conectividad.
Simular una separación lógica habitual en entornos de virtualización.
Facilitar la documentación y administración del laboratorio.
Mantener una estructura más clara que utilizar únicamente VM Network.

## Decisión sobre VLAN ID
En esta fase se utiliza:

VLAN ID: 0

Esto significa que no se aplica etiquetado VLAN dentro de ESXi.

La decisión se toma porque el laboratorio está desplegado sobre VMware Workstation usando red NAT mediante VMnet8, sin switches físicos gestionables ni trunk VLAN real.

Por tanto, la separación realizada en esta fase es lógica y administrativa, no una segmentación VLAN real.

La implementación de VLANs queda como posible mejora futura del laboratorio.

## Configuración realizada en ESXi-01
Se accedió al host mediante navegador:

https://192.168.2.10

Ruta utilizada en la interfaz web:

Networking → Port groups → Add port group

Se crearon los siguientes port groups:

PG-SERVERS
PG-CLIENTS

Configuración aplicada:

Virtual switch: vSwitch0
VLAN ID: 0

## Configuración realizada en ESXi-02

Se accedió al host mediante navegador:

https://192.168.2.11

Ruta utilizada en la interfaz web:

Networking → Port groups → Add port group

Se crearon los siguientes port groups:

PG-SERVERS
PG-CLIENTS

Configuración aplicada:

Virtual switch: vSwitch0
VLAN ID: 0

## Resultado

Ambos hosts ESXi quedaron configurados con la misma estructura de port groups.

| Host    | Port groups configurados                               | Estado   |
| ------- | ------------------------------------------------------ | -------- |
| ESXi-01 | Management Network, VM Network, PG-SERVERS, PG-CLIENTS | Correcto |
| ESXi-02 | Management Network, VM Network, PG-SERVERS, PG-CLIENTS | Correcto |

## capturas

![Puertos-esxi-02](../screenshots/esxi-02/02-esxi-grupo-puertos.png)

![Puertos-esxi-01](../screenshots/esxi-01/01-esxi-grupo_puertos2.png)


## Validación

La validación de esta fase consiste en comprobar que ambos hosts ESXi muestran los port groups creados correctamente desde la interfaz web.

Port groups esperados:

Management Network
VM Network
PG-SERVERS
PG-CLIENTS

Además, en fases posteriores se utilizarán estos port groups para conectar máquinas virtuales según su función dentro del laboratorio.

## Conclusión
La configuración de redes virtuales se completó correctamente en ambos hosts ESXi.

El laboratorio queda preparado para desplegar máquinas virtuales separando de forma lógica servidores y clientes mediante port groups específicos.

Aunque en esta fase no se aplican VLANs reales, la configuración permite trabajar conceptos fundamentales de redes virtuales en VMware ESXi, como vSwitch, port groups y asignación de red a máquinas virtuales.