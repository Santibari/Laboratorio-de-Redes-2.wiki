## **Pregunta Punto 4**

¿Se requiere asignación dinámica y/o estática? ¿Dónde?  
¿Traducción de direcciones de forma dinámica y/o estática y/o por puertos?  
¿En qué terminales se deben configurar los servicios requeridos?  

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
- **NAT estático:** `R_Servers`  

## **Pregunta Punto 5**


