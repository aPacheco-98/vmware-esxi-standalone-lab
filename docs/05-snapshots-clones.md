# 05 - Snapshots, restauración y copia de máquinas virtuales

## Objetivo

Realizar operaciones básicas de administración sobre una máquina virtual en VMware ESXi, utilizando snapshots y mecanismos de copia/exportación.

El objetivo de esta fase es demostrar la capacidad de crear un punto de restauración previo a cambios, aplicar una modificación controlada dentro del sistema invitado, restaurar el estado anterior y documentar opciones de copia de máquinas virtuales en un entorno ESXi standalone.

---

## Máquina virtual utilizada

Las pruebas se realizaron sobre la máquina virtual creada en la fase anterior.

| Parámetro | Valor |
|---|---|
| Nombre de la VM | SRV-LINUX-01 |
| Host ESXi | ESXi-01 |
| Sistema operativo | Ubuntu Server 24.04.x |
| Red virtual | PG-SERVERS |
| Datastore | Datastore local de ESXi-01 |

---

## Uso de snapshots

Un snapshot permite guardar el estado de una máquina virtual en un momento concreto.

En este laboratorio se utilizó un snapshot para probar un cambio controlado dentro del sistema operativo invitado y posteriormente restaurar el estado anterior.

Es importante tener en cuenta que un snapshot no debe considerarse una copia de seguridad completa. Su uso está orientado a pruebas, cambios temporales, actualizaciones o validaciones puntuales.

---

## Creación del snapshot

Se creó un snapshot de la máquina virtual `SRV-LINUX-01` antes de realizar cambios en Ubuntu Server.

Ruta utilizada en la interfaz web de ESXi:

```text
Virtual Machines → SRV-LINUX-01 → Snapshots → Take snapshot
``` 

## Capturas

![Snapshot previa](../screenshots/esxi-01/05-esxi-01-take-snapshot.png)

![Archivo de prueba](../screenshots/esxi-01/05-srv-linux-01-cambio-controlado.png)

![Restaurar snapshot](../screenshots/esxi-01/05-esxi-01-restore-snapshot.png)

![Validacion de que el archivo ya no esta](../screenshots/esxi-01/05-srv-linux-01-validacion-restore.png)

![Eliminar snapshot](../screenshots/esxi-01/05-esxi-01-delete-snapshot.png)

## Conclusión

La fase de snapshots y copia/exportación permitió validar operaciones habituales de administración de máquinas virtuales en VMware ESXi.

Se comprobó que es posible crear un punto de restauración antes de aplicar cambios, modificar el sistema invitado, restaurar el estado anterior y verificar el resultado.

Esta fase aporta valor práctico al laboratorio porque refleja tareas habituales de un administrador de sistemas en entornos de virtualización.