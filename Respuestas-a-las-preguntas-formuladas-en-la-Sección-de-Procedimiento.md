Pregunta Punto 4 
¿Se requiere asignación dinámica y/o estática? ¿Dónde? ¿Traducción de direcciones de forma dinámica y/o estático y/o por puertos? ¿En qué terminales se deben configurar los servicios requeridos? 

* Asignación dinámica (DHCP):
* * Dispositivos finales de la red SOHO:

* * * Laptops, PC1-PC4, Smartphone, Tablets, impresoras, etc.

Se configuraron direcciones IP dinámicas dentro del espacio 172.18.0.0 /16.

Configuración del servidor DHCP en el dispositivo etiquetado como DHCP_Server.

* Asignación estática:
Servidores:

DHCP_Server, Printer0, Printer1, y demás servidores en SERVERS.

Dirección IP fija para asegurar accesibilidad estable.

Routers:

Interfaces WAN y LAN (por ejemplo, R_SOHO, R_Servers, ISP_NET, etc.) requieren IP estática para enrutamiento correcto.

Enlace con ISP (201.110.X.X/24) requiere IP fija asignada por el ISP.

Espacio de servidores e ISP_TX (185.190.92.X/023) también debe ser estático.