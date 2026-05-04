# 04 - Creación y administración de máquinas virtuales

## Objetivo

Crear y administrar una máquina virtual dentro de VMware ESXi para validar el funcionamiento básico del entorno de virtualización.

El objetivo de esta fase es demostrar la creación de una VM desde la interfaz web de ESXi, la asignación de recursos virtuales, la conexión a un port group específico, el uso de una ISO almacenada en datastore y la instalación de un sistema operativo invitado.

---

## Máquina virtual desplegada

Se ha creado una máquina virtual Linux ligera para evitar un consumo excesivo de recursos en el equipo físico.

| Parámetro | Valor |
|---|---|
| Nombre de la VM | SRV-LINUX-01 |
| Host ESXi | ESXi-01 |
| Sistema operativo | Ubuntu Server |
| Tipo de sistema | Linux 64-bit |
| CPU | 2 vCPU |
| Memoria RAM | 2 GB |
| Disco | 25 GB |
| Red virtual | PG-SERVERS |
| Datastore | Datastore local de ESXi-01 |

---

## Justificación técnica

Se ha utilizado una máquina virtual Linux porque permite validar el funcionamiento del entorno ESXi con bajo consumo de recursos.

Esta decisión es adecuada para un laboratorio anidado, ya que el equipo físico también debe ejecutar VMware Workstation, los hosts ESXi y el resto de componentes del entorno.

La máquina `SRV-LINUX-01` cumple varias funciones dentro del laboratorio:

- Validar la creación de máquinas virtuales en ESXi.
- Comprobar el uso del datastore local.
- Verificar la conexión de una VM a un port group.
- Probar conectividad de red desde una máquina invitada.
- Preparar el entorno para futuras pruebas de snapshots y clones.

---

## Subida de ISO al datastore

Antes de crear la máquina virtual se subió la ISO del sistema operativo al datastore local del host ESXi-01.

Ruta utilizada en la interfaz web:

```text
Storage → Datastore browser → Upload
```

## Capturas

![](../screenshots/esxi-01/04-esxi-01-iso-datastore.png)

![](../screenshots/esxi-01/04-esxi-02-maquina-virtual.png)

![](../screenshots/esxi-01/04-esxi-03-iso-datastore_mv.png)

![](../screenshots/esxi-01/04-esxi-04.conf-mv.png)

![](../screenshots/esxi-01/04-esxi-04-comprobaciones.png)

## Resultado

La máquina virtual SRV-LINUX-01 fue creada correctamente, quedó conectada al port group PG-SERVERS y permitió validar el funcionamiento básico del entorno de virtualización.

| Prueba                            | Resultado |
| --------------------------------- | --------- |
| Creación de VM                    | Correcto  |
| Arranque desde ISO                | Correcto  |
| Instalación del sistema operativo | Correcto  |
| Asignación de red PG-SERVERS      | Correcto  |
| Comprobación de IP                | Correcto  |
| Conectividad IP                   | Correcto  |
| Resolución DNS                    | Correcto  |

## Conclusión

La creación de la primera máquina virtual dentro de ESXi se completó correctamente.

Esta fase permite demostrar competencias básicas de administración de máquinas virtuales en VMware ESXi, incluyendo asignación de CPU, memoria, disco, red virtual, uso de datastore e instalación de un sistema operativo invitado.

El laboratorio queda preparado para continuar con snapshots, clones y pruebas de administración sobre máquinas virtuales.