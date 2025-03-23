# Laboratorio No. 2: Redes SOHO y Servicios IPv4

## 1. Introducción
Breve resumen del laboratorio y objetivos generales.

### Objetivos
- Afianzar los conceptos relacionados con redes LAN, WLAN, VLAN, IPv4 y Subneteo.
- Construir y configurar redes SOHO, basadas en tecnologías LAN y WLAN, interconexión WAN e IPv4 en la sala de redes emulada en Packet Tracer.
- Configurar los servicios IPv4 DHCP, DNS y NAT en redes construidas.
- Reconocer y configurar el protocolo de enrutamiento EIGRP/OSPF en las interfaces requeridas para el enrutamiento de paquetes IP dentro las redes WAN.
- Configurar un servicio de navegación basado en HTTP para contenidos Web.
- Simular y analizar el flujo de datos de los diferentes servicios a través de la red en Packet Tracer.
- Sustentar los resultados obtenidos en el laboratorio por medio de un video.
- Presentar una documentación (Wiki) del desarrollo del laboratorio en Bitbucket/GitHub.

## 2. Metodología
En esta sección se describe detalladamente el proceso de configuración de la red.

1. **Montaje de la Topología en Cisco Packet Tracer:**
   - Detalle del cableado estructurado y los dispositivos utilizados: Switch CISCO Serie 2960, Router Cisco Serie 2811, Wireless LAN Controller (WLC) 3504, y Lightweight Access Point (LAP) 3702i.
   
2. **Esquema de Direccionamiento IPv4:**
   - Creación de la tabla de direccionamiento y subneteo, con asignación de direcciones IP según los requerimientos de las VLANs.

3. **Configuración de Equipos:**
   - Configuración básica de los switches y routers según las guías recomendadas.
   - Configuración de los servicios de red como DHCP, DNS, NAT y HTTP.

## 3. Configuraciones Realizadas
Aquí se documentan todas las configuraciones de los dispositivos de red.

- **VLANs y Subneteo:**
  - Detalle de la configuración de VLANs y la verificación de su funcionamiento.
  
- **Protocolos de Enrutamiento:**
  - Configuración de los protocolos EIGRP y OSPF.

- **Servicios de Red:**
  - Configuración de DHCP, DNS, NAT, HTTP y otros servicios.

### Comandos utilizados
```bash
# Comando para configurar VLANs en Cisco:
Switch# vlan 10
Switch(vlan)# name VLAN10

# Comando para configurar OSPF:
Router(config)# router ospf 1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0
