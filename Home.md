# 🌐 Lab#2 - Redes SOHO y Servicios IPv4

**Integrantes:**
Santiago Bazzani 
Gabriela Zambrano
Cristian Castañeda

Esta wiki documenta cómo se desarrolló la solución para el Laboratorio No. 2 de Redes y Servicios IPv4 Del segundo corte, donde se construye y configura una red SOHO (Small Office/Home Office) con los servicios y protocolos correspondientes. Se utiliza Cisco Packet Tracer para simular la topología de red y los servicios de enrutamiento, DHCP, DNS y NAT necesarios para una correcta interconexión.

En este laboratorio, se trabajan los conceptos de VLANs, direccionamiento IPv4, enrutamiento dinámico y servicios web, con el objetivo de construir una red funcional que garantice el flujo adecuado de datos entre diferentes dispositivos en una red SOHO.

## Objetivo
Desarrollar y configurar una red SOHO funcional con servicios IPv4, incluyendo DHCP, DNS, NAT, enrutamiento EIGRP/OSPF y servicios HTTP, utilizando Cisco Packet Tracer.

## Procedimiento

### Esquema de Direccionamiento IPv4

### 1. Análisis de la Red

En base a los requerimientos de las VLANs, se distribuyen las direcciones IP como sigue:

- **VLAN 30** y **VLAN 50** requieren 1022 clientes cada una.
- **VLAN 99** y **VLAN 65** requieren 254 clientes cada una.

### 2. Determinar el Número de Subredes

Para satisfacer las necesidades de las VLANs, utilizamos la fórmula de subredes para calcular el número de bits necesarios para cubrir los requerimientos de los clientes. A continuación, explico el procedimiento para cada VLAN:

### Para la **VLAN 30** y **VLAN 50**:
- Requieren 1022 direcciones IP.
- Se necesita al menos 1024 direcciones IP para cada VLAN. 
  - Recordemos que el número de direcciones IP debe ser una potencia de 2, por lo que tomamos 1024 (ya que 1024 = 2^10). 
- Necesitamos **10 bits** para los hosts en cada subred.

La fórmula general para el cálculo de la cantidad de bits para los hosts es:

- Donde `n` es el número de bits.
- Restamos 2 porque una dirección IP es para la dirección de red y otra para la dirección de broadcast.

Para **1024 direcciones** necesitamos una máscara de subred con **10 bits** para los hosts, lo que nos lleva a una máscara de **255.255.254.0 (/23)**.

### Para la **VLAN 99** y **VLAN 65**:
- Requieren 254 direcciones IP.
- Se necesita al menos 256 direcciones IP para cada VLAN. 
  - De nuevo, esto corresponde a 2^8 = 256 direcciones, por lo que tomamos **8 bits** para los hosts.
  
Siguiendo la misma fórmula para el cálculo de la cantidad de bits para los hosts:

- En este caso, para 256 direcciones, se necesitan **8 bits** para los hosts, lo que nos lleva a una máscara de subred con **255.255.255.0 (/24)**.

### Resumen de Cálculo de Subredes:

- **VLAN 30 y VLAN 50**:
  - Se requiere una subred con **10 bits** para los hosts.
  - Máscara de subred: **255.255.254.0 (/23)**.
  
- **VLAN 99 y VLAN 65**:
  - Se requiere una subred con **8 bits** para los hosts.
  - Máscara de subred: **255.255.255.0 (/24)**.


### 3. Subneteo

Partimos de la red `192.168.0.0/16` y dividimos las subredes de acuerdo con las necesidades de cada VLAN:

| **VLAN** | **Dirección de Red** | **Máscara de Subred** | **Dirección de Broadcast** | **Rango de Hosts**          |
|----------|----------------------|-----------------------|----------------------------|----------------------------|
| VLAN 30  | 192.168.0.0          | 255.255.254.0 (/23)   | 192.168.1.255             | 192.168.0.1 a 192.168.1.254|
| VLAN 50  | 192.168.2.0          | 255.255.254.0 (/23)   | 192.168.3.255             | 192.168.2.1 a 192.168.3.254|
| VLAN 99  | 192.168.4.0          | 255.255.255.0 (/24)   | 192.168.4.255             | 192.168.4.1 a 192.168.4.254|
| VLAN 65  | 192.168.5.0          | 255.255.255.0 (/24)   | 192.168.5.255             | 192.168.5.1 a 192.168.5.254|

### 4. Asignación de Direcciones IP a Componentes

La siguiente tabla muestra la asignación de direcciones IP que le dimos con base a al grupo (somos el grupo 3),  para cada dispositivo según la VLAN correspondiente:

| **Dispositivo**          | **VLAN** | **Dirección IP**     | **Máscara de Subred** | **Puerta de Enlace**   |
|--------------------------|----------|----------------------|-----------------------|------------------------|
| Router ISP_NET           | -        | 192.168.0.1          | 255.255.254.0         | -                      |
| Router ISP_SOHO          | -        | 192.168.2.1          | 255.255.254.0         | -                      |
| Router R_Servers         | -        | 192.168.4.1          | 255.255.255.0         | 192.168.4.254          |
| Switch SW1_Intranet      | 30       | 192.168.0.3          | 255.255.254.0         | 192.168.0.1            |
| Switch SW2_Intranet      | 50       | 192.168.2.3          | 255.255.254.0         | 192.168.2.1            |
| Switch SW3_Intranet      | 30       | 192.168.0.4          | 255.255.254.0         | 192.168.0.1            |
| Switch SW3_Intranet      | 50       | 192.168.2.4          | 255.255.254.0         | 192.168.2.1            |
| Switch SW_DMZ            | 99       | 192.168.4.2          | 255.255.255.0         | 192.168.4.254          |
| Switch SW_DMZ            | 65       | 192.168.5.2          | 255.255.255.0         | 192.168.5.254          |
| Server DHCP              | 99       | 192.168.4.10         | 255.255.255.0         | 192.168.4.254          |
| Server Web               | 65       | 192.168.5.10         | 255.255.255.0         | 192.168.5.254          |
| Server DNS               | 99       | 192.168.4.11         | 255.255.255.0         | 192.168.4.254          |
| PC1                       | 30       | 192.168.0.10         | 255.255.254.0         | 192.168.0.1            |
| PC2                       | 30       | 192.168.0.11         | 255.255.254.0         | 192.168.0.1            |
| PC3                       | 50       | 192.168.2.10         | 255.255.254.0         | 192.168.2.1            |
| PC4                       | 50       | 192.168.2.11         | 255.255.254.0         | 192.168.2.1            |
| Printer1                 | 99       | 192.168.4.12         | 255.255.255.0         | 192.168.4.254          |
| Printer2                 | 65       | 192.168.5.12         | 255.255.255.0         | 192.168.5.254          |
| TabletPC                 | 30       | 192.168.0.12         | 255.255.254.0         | 192.168.0.1            |
| Laptop                   | 50       | 192.168.2.12         | 255.255.254.0         | 192.168.2.1            |
| Smartphone               | 50       | 192.168.2.13         | 255.255.254.0         | 192.168.2.1            |
| WLC-PT                   | 30       | 192.168.0.21         | 255.255.254.0         | 192.168.0.1            |
| LAP1                      | 99       | 192.168.4.20         | 255.255.255.0         | 192.168.4.254          |



### 5. Configuración de VLANs y Puertos

La asignación de puertos en los switches según las VLANs es la siguiente:

- **VLAN 30**: Puertos 1-10 en el Switch SW1.
- **VLAN 50**: Puertos 11-20 en el Switch SW1.
- **VLAN 99**: Puertos 21-30 en el Switch SW_DMZ.
- **VLAN 65**: Puertos 31-40 en el Switch SW_DMZ.

### 6. Configuración de Enlaces de Red

Los enlaces entre dispositivos deben configurarse de acuerdo con las direcciones IP asignadas y las VLANs a las que pertenecen. En el Apartado de Configuracion de la Red expanderemos mas de este tema.


## Contenido de la Wiki
- [**Configuración de la Red**](./Configuracion)
- [**Tipos y Topologías de Red**](./Tipos_Topologias)
- [**Arquitecturas y Servicios**](./Arquitecturas_Servicios)
- [**Protocolos y Modelos**](./Protocolos_Modelos)
- [**Pruebas y Resultados**](./Pruebas_Resultados)
- [**Referencias**](./Referencias)
