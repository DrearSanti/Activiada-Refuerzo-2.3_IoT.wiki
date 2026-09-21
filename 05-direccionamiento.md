# 5. Direccionamiento y enrutamiento

## 5.1 Plan de direccionamiento

| Segmento | Rango | Máscara | Estándar |
|---|---|---|---|
| Campo Zona A | 192.168.10.0/24 | 255.255.255.0 | RFC 1918 |
| Campo Zona B | 192.168.20.0/24 | 255.255.255.0 | RFC 1918 |
| Enlace WAN Zona A | 198.51.100.0/30 | 255.255.255.252 | RFC 5737 |
| Enlace WAN Zona B | 100.64.0.0/30 | 255.255.255.252 | RFC 6598 |
| Plataforma IoT | 203.0.113.0/24 | 255.255.255.0 | RFC 5737 |

## 5.2 Asignaciones

Campo Zona A:

| Equipo | Interfaz | Dirección |
|---|---|---|
| R-CAJICA | Gi0/0 | 192.168.10.1 |
| GW-A | Fa0 | 192.168.10.10 |
| ND-CHIA-01 | Wireless0 | 192.168.10.21 |
| ND-CAJI-01 | Wireless0 | 192.168.10.22 |

Campo Zona B:

| Equipo | Interfaz | Dirección |
|---|---|---|
| R-COGUA | Gi0/0 | 192.168.20.1 |
| GW-B | Fa0 | 192.168.20.10 |
| ND-COGU-01 | Wireless0 | 192.168.20.21 |
| ND-ZIPA-01 | Wireless0 | 192.168.20.22 |

Interconexión y plataforma:

| Equipo | Interfaz | Dirección |
|---|---|---|
| R-CAJICA | Gi0/1 | 198.51.100.1 |
| R-ISP | Gi0/0 | 198.51.100.2 |
| R-ISP | Gi0/1 | 100.64.0.1 |
| R-COGUA | Gi0/1 | 100.64.0.2 |
| R-ISP | Gi0/2 | 203.0.113.1 |
| PLAT-BROKER | Fa0 | 203.0.113.10 |
| DASH-01 | Fa0 | 203.0.113.20 |

[VERIFICAR: confirmar cada asignación de interfaz contra el archivo .pkt final. Durante el montaje algunas conexiones cambiaron de puerto respecto al plan inicial.]

Los conmutadores y puntos de acceso no reciben dirección IP, ya que operan en capa 2 y no participan en el reenvío de paquetes.

## 5.3 Criterio de dimensionamiento

Las redes con equipos emplean prefijo /24, que ofrece 254 direcciones útiles. El dimensionamiento es holgado de forma intencional: un sistema de monitoreo crece incorporando puntos, y renumerar una red de campo desplegada tiene un costo operativo que no se justifica ahorrar.

Los enlaces entre enrutadores emplean prefijo /30, que ofrece exactamente dos direcciones útiles. En un enlace punto a punto no existe ni puede existir un tercer equipo, por lo que cualquier dimensionamiento mayor desperdicia espacio de direccionamiento.

## 5.4 Uso de rangos reservados

El direccionamiento público de la documentación emplea los bloques reservados para documentación y ejemplos definidos en el RFC 5737, de modo que ningún diagrama o configuración publicada utilice direcciones asignadas a terceros reales.

El enlace de Zona B emplea el espacio compartido definido en el RFC 6598. Esta elección no es convencional sino descriptiva: es el rango que un operador móvil asigna a un suscriptor bajo CGNAT, y su uso documenta de forma explícita la condición de acceso del gateway rural.

## 5.5 Traducción de direcciones

Ambos sitios de campo aplican traducción de direcciones con sobrecarga de puertos en su enrutador de borde. La lista de control de acceso se define por subred completa y no por equipo individual, de modo que la incorporación de nuevos nodos no requiere modificar la configuración de traducción.

Configuración aplicada en el enrutador de sitio: