# 🌐 Lab#2 - Redes SOHO y Servicios IPv4

**Integrantes:**
Santiago Bazzani 
Gabriela Bejarano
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

Partimos de la red ` 172.17.3.0/24 ` y dividimos las subredes de acuerdo con las necesidades de cada VLAN:

| **VLAN** | **Subred**         | **Dirección de IP**   | **Máscara de Subred** | **Rango de IPs**        | **Dirección de Broadcast** |
|----------|--------------------|-----------------------|-----------------------|-------------------------|----------------------------|
| **VLAN 30** | Guest            | 172.17.3.1/24         | 255.255.255.0         | 172.17.3.1 - 172.17.3.50  | 172.17.3.255              |
| **VLAN 50** | Internal         | 172.17.5.1/24        | 255.255.255.0         | 172.17.3.51 - 172.17.3.100 | 172.17.3.255              |
| **VLAN 65** | Server, Printer, TI Staff | 172.17.65.1/24      | 255.255.255.0         | 172.17.3.101 - 172.17.3.150 | 172.17.3.255              |
| **VLAN 99** | Native           | 172.17.99.1/24       | 255.255.255.0         | 172.17.3.151 - 172.17.3.200 | 172.17.3.255              |


### 4. Asignación de Direcciones IP a Componentes

La siguiente tabla muestra la asignación de direcciones IP que le dimos con base a al grupo (somos el grupo 3),  para cada dispositivo según la VLAN correspondiente:

| **Dispositivo**          | **VLAN** | **Dirección IP**     | **Máscara de Subred** | **Puerta de Enlace**   |
|--------------------------|----------|----------------------|-----------------------|------------------------|
| Router ISP_NET           | -        | 86.106.77.3          | 255.255.255.0         | -                      |
| Router ISP_SOHO          | -        | 172.17.33.1           | 255.255.254.0         | -                      |
| Router ISP_TX            | -        | 185.190.95.1         | 255.255.254.0         | -                      |
| Router ISP_BOG           | -        | 201.110.3.1          | 255.255.254.0         | -                      |
| Router R_Servers         | -        | 172.17.3.2           | 255.255.255.0         | 172.17.3.254           |
| Switch SW1_Intranet      | 30       | 172.17.3.3           | 255.255.254.0         | 172.17.3.1            |
| Switch SW2_Intranet      | 50       | 172.17.3.4           | 255.255.254.0         | 172.17.3.2            |
| Switch SW3_Intranet      | 30       | 172.17.3.5           | 255.255.254.0         | 172.17.3.1            |
| Switch SW3_Intranet      | 50       | 172.17.3.6           | 255.255.254.0         | 172.17.3.2            |
| Switch SW_DMZ            | 99       | 172.17.3.7           | 255.255.255.0         | 172.17.3.254          |
| Switch SW_DMZ            | 65       | 172.17.3.8           | 255.255.255.0         | 172.17.3.254          |
| Server DHCP              | 99       | 172.17.3.9           | 255.255.255.0         | 172.17.3.254          |
| Server Web               | 65       | 185.190.95.2         | 255.255.255.0         | 172.17.3.254          |
| Server DNS               | 99       | 185.190.95.3         | 255.255.255.0         | 172.17.3.254          |

**Referencia Guia:**
Direccionamiento IPv4 y subneteo
YUIhLfNOEO2vEp6k, "Direccionamiento IPv4 y Subredes (Explicado)," YouTube, 22-Sep-2020. [Online]. Available: https://youtu.be/SHbBso63X38?si=YUIhLfNOEO2vEp6k. [Accessed: 28-Mar-2025].

### 5. Configuración de VLANs y Puertos

La asignación de puertos en los switches según las VLANs es la siguiente:

- **VLAN 30**: Fa0/0 - 1.
- **VLAN 50**: Fa0/13 FA0/2.
- **VLAN 99**: nativa
- **VLAN 65**: Fa0/4 - 5 y Fa0/24.

### 6. Configuración de Enlaces de Red

### Vista de Racks:

En esta parte se puede ver la imagen de los racks de equipos donde se encuentran los dispositivos de red, como los switches y routers. Se puede observar que en cada rack hay varios equipos colocados de manera ordenada, lo cual es típico en un entorno de red donde se agrupan los dispositivos de forma que sea fácil mantenerlos y gestionarlos.

![image](https://github.com/user-attachments/assets/5f124c6f-4a68-46f9-9ad6-492ed0ce9455)

### Vista sala de redes:

En la parte inferior de la imagen, se muestra la topología de la sala de redes, que es donde están ubicados los dispositivos finales como PCs y otros equipos.

**Referencia Guia:**
Diseño físico de cableado estructurado en Packet Tracer
BUGhZktDp0lkl1iG, "Como hacer un Diseño Físico de un cableado estructurado de Red en Packet Tracer," YouTube, 30-Nov-2021. [Online]. Available: https://youtu.be/2E57EgdAGDs?si=BUGhZktDp0lkl1iG. [Accessed: 28-Mar-2025].

![image](https://github.com/user-attachments/assets/6b4cd1c0-b625-4b2b-a2d4-f689dddfbe2f)

### Vista de Topología de red

![image](https://github.com/user-attachments/assets/39de2b7f-8cf0-4136-9ad9-6bee72306872)

Esta imagen presenta una red SOHO (Small Office/Home Office) con una estructura organizada y segmentada. Los elementos clave incluyen:

- Segmentación de la Red en VLANs
La red está dividida en varias VLANs (65, 50, 30), lo que permite una segmentación eficiente del tráfico y la organización de los dispositivos de la red. Cada VLAN está conectada a un router que gestiona el enrutamiento y la interconexión entre las VLANs.

- Red SOHO
El **router SOHO** actúa como el dispositivo central que conecta la red interna con la red externa a través del router ISP_NET. Este router está configurado para manejar varias interfaces, lo que permite la conectividad de los dispositivos dentro de la red interna, como PCs, impresoras y dispositivos móviles.

- Conexión a Internet
La red está conectada a **Internet** mediante el router ISP_NET. Este enrutador gestiona el tráfico de salida y entrada de la red SOHO, proporcionando acceso a recursos externos y servicios en línea a los dispositivos internos.

- Servidores
Se observan **servidores dedicados** dentro de la topología, como servidores DNS, DHCP y Web. Estos servidores proporcionan servicios esenciales para la red SOHO, como la asignación de direcciones IP (DHCP), la resolución de nombres (DNS), y el alojamiento de contenido web.

- Dispositivos Terminales
La topología incluye una variedad de dispositivos terminales conectados a la red, tales como PCs, laptops, smartphones y otros dispositivos de red como impresoras. Estos dispositivos están conectados a los switches, que permiten la comunicación eficiente dentro de la red local.

- Enlaces Físicos y Switches
Los **switches** conectan los dispositivos terminales entre sí y permiten la comunicación dentro de cada VLAN. Los enlaces físicos entre dispositivos, como el uso de cables entre routers y switches, son fundamentales para la conectividad en la red.

- Conectividad y Acceso a Servicios
Los usuarios dentro de la red SOHO pueden acceder a servicios web a través de los servidores dedicados, y la red está configurada para garantizar un acceso adecuado a recursos tanto internos (como impresoras y PCs) como externos (Internet y servicios de proveedores).

### Configuración de server DHCP

En la topología de red que vimos antes, el servidor DHCP proporcionará direcciones IP dinámicamente a los dispositivos en cada VLAN. Esto permite a los PCs y otros dispositivos conectados a las VLANs 99, 65, 50, y 30 obtener sus direcciones IP sin necesidad de una configuración manual.

![image](https://github.com/user-attachments/assets/994dd5dd-ca1d-4693-a3c7-f2e559243632)

#### Pruebas de Conexión DHCP:
Se Probo la conexión DHCP para el PC1 dando como resultados que su conexión fue exitosa 

![image](https://github.com/user-attachments/assets/450dbe4f-0fe1-459f-9951-c20eba15a60f)


### Configuración de Router SOHO

La configuración del router SOHO, representada en las imágenes, muestra cómo se gestionan las interfaces utilizando Cisco IOS para establecer la conectividad en una red. En primer lugar, se observa la configuración de las interfaces, como **Serial0/3/0** y **FastEthernet0/1**, donde se asignan direcciones IP estáticas (por ejemplo, `10.10.10.1` con la máscara de subred `255.0.0.0`). En la salida del comando `show ip interface brief`, se puede ver el estado de estas interfaces, algunas de las cuales están "administrativamente abajo" (`down`), lo que indica que no están habilitadas o activadas. Las interfaces **Serial0/3/1** y **Serial0/3/0** también cambian de estado entre "up" y "down", lo que refleja los cambios en la conectividad física de las interfaces, mientras que las interfaces de **FastEthernet** están configuradas y operativas para permitir la comunicación dentro de la red interna.

![image](https://github.com/user-attachments/assets/164cc2be-5bcc-4558-935b-f835c8358ec8)

En cuanto a las rutas, el comando `show ip route` muestra las conexiones de red configuradas en el router. Las rutas indican que el router tiene acceso directo a varias redes a través de sus interfaces **FastEthernet**, lo que asegura la conectividad dentro de la red local. Sin embargo, el comando también revela que no se ha configurado una **puerta de enlace por defecto**, lo que significa que el router no tiene una ruta predeterminada para dirigir el tráfico hacia redes externas. Esta configuración es fundamental para establecer un enrutamiento adecuado dentro de la red y garantizar que los dispositivos conectados al router puedan comunicarse eficazmente con otros dispositivos dentro y fuera de la red SOHO.

![image](https://github.com/user-attachments/assets/50a1f8b9-a906-49ed-9119-11711150e490)

### Configuración WEB_Server

La imagen muestra la configuración de un servidor web (`WEB_Server`) en Cisco Packet Tracer, donde se administran los servicios HTTP y HTTPS. En este caso, el servicio **HTTP** está habilitado (`On`), lo que permite que el servidor responda a solicitudes web a través del protocolo HTTP. Por otro lado, el servicio **HTTPS** está deshabilitado (`Off`), lo que significa que no se está utilizando cifrado para las conexiones. Además, se presenta un **gestor de archivos**, donde se alojan varios archivos HTML, como `copyrights.html`, `helloworld.html`, `image.html`, `index.html`, y `scg.net.html`, junto con un archivo de imagen llamado `cscoptlogo177x111.jpg`.

![image](https://github.com/user-attachments/assets/43debb5e-f7c5-4a9c-8929-e4dfa32b360e)

### Configuración Router ISP_BOG

En la configuración del router **ISP_BOG**, se observa que se ha configurado la interfaz **Serial0/3/0** con la dirección IP `10.10.10.2 255.255.255.252` y la interfaz **Serial0/3/1** con la dirección IP `10.10.10.3 255.255.255.252`. El proceso de configuración comienza con la habilitación de las interfaces, y se observa que la interfaz **Serial0/3/0** cambia de estado varias veces entre "up" y "down", lo que podría indicar una fluctuación en la conexión física o un problema de configuración. Luego, se realizan ajustes en las direcciones IP y se corrigen los errores al configurar las interfaces con las máscaras de subred correctas.

![image](https://github.com/user-attachments/assets/f83de193-f0aa-45ab-b1d1-ae3cd7d9f9fd)

### Configuración Router ISP_NET

El router **ISP_NET** tiene configurada la interfaz **Serial0/3/0** con la dirección IP `10.10.10.4 255.255.255.252` y la interfaz **Serial0/3/1** con la dirección IP `10.10.10.5 255.255.255.252`. La configuración muestra que se están realizando ajustes en las interfaces seriales para habilitar la conectividad. Después de configurar las interfaces, el router ISP_NET está listo para ser utilizado en el enrutamiento de tráfico entre las redes internas y externas, permitiendo la conectividad entre el resto de los routers y dispositivos en la red.

![image](https://github.com/user-attachments/assets/8c19cee2-c27a-4bf5-bd55-4b505a6fa244)

### Configuración ISP_TX

La configuración del router **ISP_TX** muestra que la interfaz **Serial0/3/0** está configurada con la dirección IP `10.10.10.6 255.255.255.252` y la interfaz **Serial0/3/1** con la dirección IP `10.10.10.7 255.255.255.252`. La configuración incluye un ajuste de direcciones IP para cada interfaz serial, lo que asegura que las rutas entre los routers se mantengan adecuadas. Al igual que en los otros routers, se observa el cambio de estado de las interfaces, lo que puede indicar que las interfaces se están habilitando correctamente o que hay problemas con la conectividad de las mismas.

![image](https://github.com/user-attachments/assets/d5a3878b-e364-4316-9fc8-a8244ff030fb)

### Configuración Router R_Servers

En el router **R_Servers**, se configuran las interfaces **Serial0/3/0** y **Serial0/3/1** con las direcciones IP `10.10.10.6 255.255.255.252` y `10.10.10.7 255.255.255.252`, respectivamente. Se utilizan las direcciones IP para permitir la conectividad entre las diferentes interfaces de los routers conectados y para garantizar que la red de servidores tenga la capacidad de recibir y enviar tráfico a través de las interfaces correctas. Como en las otras configuraciones, las interfaces seriales están activadas y configuradas para establecer una conexión estable entre los dispositivos de la red.

![image](https://github.com/user-attachments/assets/5f27bb38-f016-4876-9911-08da86487813)


# Respuestas a las preguntas formuladas en la Sección de Procedimiento

## **Pregunta Punto 4 y 5**

¿Se requiere asignación dinámica y/o estática? ¿Dónde?  
¿Traducción de direcciones de forma dinámica y/o estática y/o por puertos?  
¿En qué terminales se deben configurar los servicios requeridos?  


**Referencia Guia:**  
Creación y configuración de una red LAN en Packet Tracer
oUwIxHyQhBX0jX8, "CREAR una RED LAN en Packet Tracer | Configurar RED LAN," YouTube, 15-May-2022. [Online]. Available: https://youtu.be/X0vnbC-Nlgo?si=oUwIxHyQhBX0jX8. [Accessed: 28-Mar-2025].

### Asignación dinámica (DHCP):

**Dispositivos finales de la red SOHO:**  

- Laptops, PC1-PC4, Smartphone, Tablets, impresoras, etc.
- Se configuraron direcciones IP dinámicas dentro del espacio `172.17.3.0/24`.

### Asignación estática:

**Servidores:**  

- Servidores en `SERVERS`.
- Dirección IP fija para asegurar accesibilidad estable.

**Routers:**  
Se configuraron las interfaces WAN y LAN (`R_SOHO`, `R_Servers`, `ISP_NET`, etc.) con IP estática para un enrutamiento correcto.

### Traducción de direcciones

**NAT estático:**
Para permitir el acceso desde Internet a servidores internos, redireccionando al Web_Server y DNS_Server.

### Servicios y terminales:

- **Asignación Dinámica** `DHCP`  
- **NAT estático:** `R_SOHO`  

### Pruebas de Conexión DHCP para nodos terminales:

Se Probo la conexión DHCP para el PC1 dando como resultados que su conexión fue exitosa 
![image](https://github.com/user-attachments/assets/450dbe4f-0fe1-459f-9951-c20eba15a60f)


**Nodos Intermedios**
Comando TCP/IP: `show ip interface brief`

- R_SOHO
![image](https://github.com/user-attachments/assets/b102c591-7677-43bd-92db-dbb43febcb60)

## **Pregunta Punto 7**
Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.
Comando TCP/IP: `show vlan`

**Configuración de Vlans SW0**

![image](https://github.com/user-attachments/assets/7aad8de2-4127-4a80-b6bf-2831b2a7d6f7)

**Configuración de Vlans SW1**

![image](https://github.com/user-attachments/assets/1e63acb2-b99f-42de-8db2-93d6fa84b504)

**Configuración de Vlans SW2**

![image](https://github.com/user-attachments/assets/79cf337e-2057-42e8-a311-ce61c28b3334)

**Referencia Guia:**
Configuración básica de VLANs y enrutamiento InterVLAN
O. Jh8, "Basic Configuration of VLANS, Switchports and InterVLAN Routing," YouTube, 28-Jun-2023. [Online]. Available: https://youtu.be/ojh8_BDcXyI?si=91BXj0wXZ1b-kHNw. [Accessed: 28-Mar-2025].

## **Pregunta Punto 8**
Verifique que haya conectividad entre las PCs y dispositivos móviles pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs y dispositivos móviles tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada


Comando TCP/IP: `ping`

De Vlan 50 a Vlan 50, Se realizaron  pruebas usando la simulación de cisco para ver la conectividad de las vlan, en este caso las la conexión entre vlan iguales dio como resultado exitoso.  

![image](https://github.com/user-attachments/assets/3f7189be-73a3-43ec-a208-c0c4cdfff94c)

De Vlan 50 a Vlan 30, Se realizaron pruebas usando la simulación de Cisco para ver la conectividad entre vlans, donde se pudo ver que las conexiones entre estas son exitosas

![image](https://github.com/user-attachments/assets/7f71b483-ceeb-49dc-9650-90f05df023b2)


## **Pregunta Punto 9**
 Si en el punto 8 encuentra problema(s) de conectividad, proponga y configure una solución al problema(s) identificado(s). Realice nuevamente las pruebas de conectividad para verificar su configuración. Capture la verificación realizada

## **Pregunta Punto 10**

Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.

Para verificar esta información, se utilizó el comando `show spanning-tree`. Al ejecutar este comando en los switches de la red, se pudo observar que **Switch0 ** ha sido seleccionado como el puente raíz (Root Bridge). Esta designación se debe a que Switch0 presenta la prioridad más baja en comparación con los demás switches de la red, lo que le otorga la condición de raíz dentro del protocolo Spanning Tree (STP) para cada VLAN configurada. Y le permite actuar como punto de referencia central para calcular las rutas más eficientes y evitar bucles en la topología de red. (Error que sucedio al momento de la interconexion de vlans)

![image](https://github.com/user-attachments/assets/838bdd07-e348-4591-81d4-d93e1bd99e09)

![image](https://github.com/user-attachments/assets/1054dd10-9c15-4621-be6a-824af2f13b27)

## **Pregunta Punto 11**
Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R_SOHO. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

![image](https://github.com/user-attachments/assets/5924d39d-3514-4498-b139-1627ef233444)


Comando TCP/IP: `telnet`

## **Pregunta Punto 12**
Evalúe y configure el protocolo de enrutamiento en las interfaces de red que se requieran. Anexe la evidencias de configuración.
Hint. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP)?

Comando TCP/IP: `ip ospf`
![image](https://github.com/user-attachments/assets/d894f01c-aeb5-418a-b980-77d57299d443)


## **Pregunta Punto 13**
Prueba de trancito de Servidores DNS y WEB, en nuestro cado el dominio creado fue sagacr.net llevando a una pagina web de Redes.

**Referencia Guia:**
Configuración de servidores DNS y Web en Packet Tracer
LdIWrps3tNqeUZCO, "Configurar SERVIDOR DNS Y WEB EN PACKET TRACER | Configurar servidor dns y http packet tracer," YouTube, 10-Oct-2022. [Online]. Available: https://youtu.be/GKQszQ4ZGwY?si=LdIWrps3tNqeUZCO. [Accessed: 28-Mar-2025].

![image](https://github.com/user-attachments/assets/511757de-cbae-4365-9258-1e28620a001d)

## **Pregunta Punto 14**
No se requirió ningún servicio adicional para el funcionamiento del la red SOHO 

# Resultados y Análisis
## Diseño Estructurado
### ¿Cuántas subredes se necesitan?
4 subredes principales, una para cada VLAN:

- VLAN 30 (Guest)

- VLAN 50 (Internal)

- VLAN 65 (Servers, Impresoras, TI Staff)

- VLAN 99 (Native/VLAN de gestión)

### ¿Cuántos dispositivos/hosts necesita cada subred?

### Asignación de VLAN y Subredes

| VLAN/Subred     | Dispositivos aproximados | Tamaño mínimo necesario         |
|-----------------|--------------------------|---------------------------------|
| VLAN 30         | 1022 clientes            | 1024 IPs  |
| VLAN 50         | 1022 clientes            | 1024 IPs   |
| VLAN 65         | 254 clientes             | 256 IPs          |
| VLAN 99         | 254 clientes             | 256 IPs      |

### ¿Qué dispositivos/interfaz hacen parte de cada subred?

VLAN 30:PC2-PC4, tablet

VLAN 50: PC1-PC3, tablet 

VLAN 65: DHCP Printer1-2, laptop

VLAN 99: native

### ¿Qué partes de la red usan direcciones privadas y cuáles públicas?

| Tipo de Dirección | Segmento                                 | Rango                              |
|-------------------|------------------------------------------|------------------------------------|
| Privada           | Red interna SOHO (VLANs 30, 50, 65, 99)  | 172.17.3.0                       |
| Pública           | Routers y servidores externos        | 185.190.95.0, 201.110.3.0, 86.106.77.3 |

### ¿Cómo se asignarán las direcciones a dispositivos/interfaz?


| Tipo de Dispositivo     | Método de Asignación           |
|-------------------------|-------------------------------|
| PCs, móviles, etc            | DHCP automático               |
| Routers                 | IP estática manual            |
| Servidores              | IP estática manual            |
| Switches de gestión     | IP estática en VLAN           |

### Tabla de Subneteo y direccionamiento de la red

Este elemento se encuentra en la parte superior del Paso 3 del procedimiento.

### Flujo Bidireccional de Datos
![Demostración](https://github.com/Santibari/Laboratorio-de-Redes-2/raw/main/video_flujo.gif)}

## Retos Presentados durante el desarrollo de la practica

El primer reto fue que el servidor DHCP no asigna las direcciones ips. El problema con el servidor DHCP que no asignaba direcciones IP se resolvió verificando la configuración del servidor y asegurándose de que el rango de direcciones IP no tuviera conflictos con las direcciones estáticas ya asignadas. Además, se revisó la conectividad de red y las configuraciones de VLAN para garantizar que el tráfico DHCP llegara correctamente al servidor. Tras reiniciar el servicio DHCP y confirmar que los dispositivos estaban configurados para obtener direcciones automáticamente, el servidor comenzó a asignar las IPs correctamente.

![image](https://github.com/user-attachments/assets/85d8ee01-fa29-420a-a334-7ba6c79a9812)

![image](https://github.com/user-attachments/assets/7500ddea-bc50-4eb5-b57b-d9a3a461aed6)

El segundo reto ocurrió al configurar el punto de acceso (Access Point) y el controlador de red inalámbrica (WLC), ya que, al intentar integrarlos en la red SOHO, el dispositivo no cargaba correctamente. Para solucionar este problema, seguimos los consejos proporcionados en clase y decidimos configurar el punto de acceso y el WLC en un PC independiente. Una vez completada la configuración, los reincorporamos a la topología inicial, lo que permitió que funcionaran correctamente en la red.

![image](https://github.com/user-attachments/assets/18f11247-fbdb-45b5-bce3-9b27ef2935b5)

![image](https://github.com/user-attachments/assets/aa3c320d-23a0-4d4f-9d2a-8c3a79c56f9a)


# Conclusiones del Laboratorio de Redes SOHO  

La implementación de esta red SOHO permitió aplicar múltiples conceptos fundamentales en redes de datos, asegurando una configuración óptima y funcional. A continuación, se presentan las conclusiones más relevantes del proceso:

## 1️⃣ Diseño estructurado y segmentación eficiente  
La segmentación de la red mediante *VLANs* permitió una mejor organización de los dispositivos, asegurando una distribución adecuada del tráfico y evitando la saturación de la red. Además, la separación por VLANs mejoró la seguridad al restringir la comunicación entre grupos de dispositivos según su función.  

## 2️⃣ Asignación adecuada de direcciones IP  
Se implementó una estrategia de direccionamiento combinando *IPs dinámicas y estáticas*, lo que permitió optimizar la gestión de direcciones dentro de la red.  

- Los *servidores y dispositivos críticos* fueron configurados con *direcciones IP estáticas* para garantizar estabilidad y accesibilidad.  
- Los *dispositivos finales* recibieron direcciones de manera dinámica a través del *servidor DHCP*.  

## 3️⃣ Interconectividad entre VLANs y pruebas de conectividad  
Mediante la configuración de *Inter-VLAN Routing*, se estableció una comunicación eficiente entre las diferentes VLANs, asegurando que los dispositivos pudieran interactuar sin problemas.  

Las pruebas realizadas con comandos como:  
- ping  
- show vlan  
- ipconfig  

confirmaron que la conectividad se estableció correctamente y que los dispositivos se comunicaban de acuerdo con la configuración prevista.  

## 4️⃣ Implementación de NAT y acceso externo  
Para permitir el acceso a los servidores internos desde Internet, se configuró *NAT estático*, asegurando que los servicios esenciales como el servidor web y el servidor DNS fueran accesibles de manera controlada y segura.  

Esta configuración garantizó la disponibilidad de los recursos internos sin comprometer la seguridad de la red.  

## 5️⃣ Prevención de bucles de red con STP  
La activación del protocolo *Spanning Tree (STP)* permitió evitar bucles dentro de la red, mejorando la estabilidad y asegurando un flujo de tráfico eficiente entre los dispositivos conectados a los switches.  

Se verificó que *Switch0 fue asignado como puente raíz* debido a su menor prioridad, consolidando la estructura de la red.  

## 6️⃣ Optimización del enrutamiento con OSPF  
Para garantizar una distribución eficiente del tráfico entre los routers, se implementó el protocolo de enrutamiento *OSPF*, lo que permitió una actualización dinámica de las rutas y una mejor gestión del tráfico dentro de la red.  

## 7️⃣ Accesibilidad y gestión remota de la red  
Se habilitó el acceso remoto a través de *Telnet*, lo que permitió administrar los switches y routers de manera remota, facilitando la gestión y monitoreo de la red sin necesidad de acceso físico a los dispositivos.  

## 8️⃣ Resultados obtenidos y aprendizajes clave  
La implementación de esta red demostró la importancia de:  

- Un *diseño bien estructurado*.  
- La *correcta asignación de direcciones IP*.  
- La *configuración de protocolos esenciales* para garantizar una conectividad eficiente y segura.  

Además, permitió comprender la relevancia de herramientas de diagnóstico para la verificación y solución de problemas en redes de datos. 🚀

### Referencias
1. **Configuración básica de VLANs y enrutamiento InterVLAN**  
   O. Jh8, "Basic Configuration of VLANS, Switchports and InterVLAN Routing," YouTube, 28-Jun-2023.  
   [Online]. Available: [https://youtu.be/ojh8_BDcXyI?si=91BXj0wXZ1b-kHNw](https://youtu.be/ojh8_BDcXyI?si=91BXj0wXZ1b-kHNw).  
   [Accessed: 28-Mar-2025].  

2. **Creación y configuración de una red LAN en Packet Tracer**  
   oUwIxHyQhBX0jX8, "CREAR una RED LAN en Packet Tracer | Configurar RED LAN," YouTube, 15-May-2022.  
   [Online]. Available: [https://youtu.be/X0vnbC-Nlgo?si=oUwIxHyQhBX0jX8](https://youtu.be/X0vnbC-Nlgo?si=oUwIxHyQhBX0jX8).  
   [Accessed: 28-Mar-2025].  

3. **Configuración de servidores DNS y Web en Packet Tracer**  
   LdIWrps3tNqeUZCO, "Configurar SERVIDOR DNS Y WEB EN PACKET TRACER | Configurar servidor dns y http packet tracer," YouTube, 10-Oct-2022.  
   [Online]. Available: [https://youtu.be/GKQszQ4ZGwY?si=LdIWrps3tNqeUZCO](https://youtu.be/GKQszQ4ZGwY?si=LdIWrps3tNqeUZCO).  
   [Accessed: 28-Mar-2025].  

4. **Creación de VLANs y enlaces troncales con 3 switches y 1 router**  
   KsUiUcPqHPjSuWe-, "3 SWITCH Y 1 ROUTER CREACIÓN DE 3 VLAN - TRONCAL," YouTube, 12-Jul-2021.  
   [Online]. Available: [https://youtu.be/9NXdnr_n0Qc?si=KsUiUcPqHPjSuWe-](https://youtu.be/9NXdnr_n0Qc?si=KsUiUcPqHPjSuWe-).  
   [Accessed: 28-Mar-2025].  

5. **Direccionamiento IPv4 y subneteo**  
   YUIhLfNOEO2vEp6k, "Direccionamiento IPv4 y Subredes (Explicado)," YouTube, 22-Sep-2020.  
   [Online]. Available: [https://youtu.be/SHbBso63X38?si=YUIhLfNOEO2vEp6k](https://youtu.be/SHbBso63X38?si=YUIhLfNOEO2vEp6k).  
   [Accessed: 28-Mar-2025].  

6. **Diseño físico de cableado estructurado en Packet Tracer**  
   BUGhZktDp0lkl1iG, "Como hacer un Diseño Físico de un cableado estructurado de Red en Packet Tracer," YouTube, 30-Nov-2021.  
   [Online]. Available: [https://youtu.be/2E57EgdAGDs?si=BUGhZktDp0lkl1iG](https://youtu.be/2E57EgdAGDs?si=BUGhZktDp0lkl1iG).  
   [Accessed: 28-Mar-2025].  

7. **Uso de cables seriales en Packet Tracer**  
   6Bl5wNPoKZgbXccw, "Cables Seriales Packet Tracer," YouTube, 18-Aug-2019.  
   [Online]. Available: [https://youtu.be/M7_tCEAhsHc?si=6Bl5wNPoKZgbXccw](https://youtu.be/M7_tCEAhsHc?si=6Bl5wNPoKZgbXccw).  
   [Accessed: 28-Mar-2025].  

8. **Configuración de enrutamiento InterVLAN en Cisco**  
   "Inter VLAN Routing," CCNA v7 Curriculum, ITExamAnswers.net.  
   [Online]. Available: [https://itexamanswers.net/ccna-2-v7-0-curriculum-module-4-inter-vlan-routing.html#google_vignette](https://itexamanswers.net/ccna-2-v7-0-curriculum-module-4-inter-vlan-routing.html#google_vignette).  
   [Accessed: 28-Mar-2025].  

### Anexos

En la parte de Code podrás encontrar el laboratorio de redes al igual que los archivos .txt y las actas de reunión. y en el siguiente link se encuentra el video explicativo de este laboratorio. 

https://unisabanaedu-my.sharepoint.com/:v:/r/personal/santiagobari_unisabana_edu_co/Documents/Recordings/Call%20with%20Cristian%20and%201%20other-20250328_222944-Meeting%20Recording.mp4?csf=1&web=1&e=x6Ie3p&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D

![image](https://github.com/user-attachments/assets/044f0376-d087-433b-a8a6-1d41153344fd)
![image](https://github.com/user-attachments/assets/3bf7b2fa-e508-43a3-9bc3-dfac04de7ccd)
![image](https://github.com/user-attachments/assets/1d286868-ef06-4ee0-8890-c0ee3d3803fd)
![image](https://github.com/user-attachments/assets/c47bb06e-1774-402e-a131-f8986e2f75dc)



