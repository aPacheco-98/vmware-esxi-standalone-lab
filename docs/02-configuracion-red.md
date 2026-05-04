# 02 - Configuración de red de los hosts ESXi

## Objetivo

Configurar la red de administración de los hosts VMware ESXi mediante direccionamiento IP estático, hostname y servidor DNS.

Esta configuración permite acceder a cada host desde el navegador del equipo físico y administrarlo mediante la interfaz web de ESXi.

---

## Red utilizada

El laboratorio utiliza la red NAT de VMware Workstation, correspondiente a VMnet8.

Configuración detectada en el equipo físico:

| Adaptador | Red |
|---|---|
| VMnet8 | 192.168.2.0/24 |

La puerta de enlace utilizada por la red NAT de VMware Workstation es:

```text
192.168.2.2
```
## La IP del adaptador VMnet8 en Windows es:
- 192.168.2.1

## Direccionamiento asignado

| Host    | IP           | Máscara       | Gateway     | DNS     | Hostname          |
| ------- | ------------ | ------------- | ----------- | ------- | ----------------- |
| ESXi-01 | 192.168.2.10 | 255.255.255.0 | 192.168.2.2 | 8.8.8.8 | esxi-01.lab.local |
| ESXi-02 | 192.168.2.11 | 255.255.255.0 | 192.168.2.2 | 8.8.8.8 | esxi-02.lab.local |

## Configuración desde DCUI
La configuración de red se realizó desde la consola directa de ESXi, conocida como DCUI.

Ruta utilizada:
    - F2 → Configure Management Network
Apartados configurados:
    - IPv4 Configuration
    - DNS Configuration
    - Custom DNS Suffixes

## Configuración de ESXi-01

IP Address: 192.168.2.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.2
Primary DNS: 8.8.8.8
Hostname: esxi-01.lab.local

## Configuración de ESXi-02

IP Address: 192.168.2.11
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.2.2
Primary DNS: 8.8.8.8
Hostname: esxi-02.lab.local

## Validación de conectividad
Desde el equipo físico se comprobó conectividad hacia ambos hosts mediante ping.

Comandos utilizados:
ping 192.168.2.10
ping 192.168.2.11

ping 192.168.2.11

También se validó el acceso web mediante navegador:
https://192.168.2.10
https://192.168.2.11
El acceso se realizó mediante el usuario root configurado durante la instalación.

## Resultado
Ambos hosts ESXi quedaron configurados con IP estática, hostname propio, servidor DNS y acceso web funcional.

| Host    | Acceso web                                   | Estado   |
| ------- | -------------------------------------------- | -------- |
| ESXi-01 | [https://192.168.2.10](https://192.168.2.10) | Correcto |
| ESXi-02 | [https://192.168.2.11](https://192.168.2.11) | Correcto |

## Justificación técnica

Se ha utilizado direccionamiento IP estático para los hosts ESXi porque se trata de infraestructura base del laboratorio.

En un entorno real, los hosts de virtualización no deberían depender de una dirección IP dinámica para su administración. Mantener IP fija permite:

Acceso estable a la interfaz web.
Identificación clara de cada host.
Documentación precisa del laboratorio.
Reducción de problemas de administración.
Preparación para futuras fases como almacenamiento compartido o gestión centralizada.

## Decisión sobre NAT en VMware Workstation

Inicialmente se intentó trabajar con red en modo puente, pero para este laboratorio se decidió utilizar NAT mediante VMnet8.

Motivos:

Mayor estabilidad en entorno local.
Menor dependencia de la red física.
Menos problemas con adaptadores WiFi.
Aislamiento del laboratorio respecto a la red real.
Configuración suficiente para administrar ESXi desde el equipo físico

## Capturas

![Dns-Host-Esxi-02](../screenshots/esxi-01/01-esxi-dns-host.png)
![Ip_estatica Esxi-02](../screenshots/esxi-01/01-esxi-ip-estatica.png)
![Portal Web Esxi-02](../screenshots/esxi-01/01-esxi-portal-web.png)

![Dns-Host-Esxi-01](../screenshots/esxi-01/01-esxi-dns-host.png)
![Ip_estatica Esxi-01](../screenshots/esxi-01/01-esxi-ip-estatica.png)
![Portal Web Esxi-02](../screenshots/esxi-01/01-esxi-portal-web.png)

## Conclusión

La configuración de red de administración quedó correctamente aplicada en ambos hosts ESXi. El laboratorio dispone ahora de dos hosts accesibles desde el equipo físico mediante navegador web, preparados para continuar con la configuración de redes virtuales y máquinas virtuales.