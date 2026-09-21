# 3. Tecnologías y protocolos

## 3.1 Enlace de campo: nodo a gateway

| Tecnología | Alcance típico | Consumo | Tasa de datos | Aplicabilidad al caso |
|---|---|---|---|---|
| Wi-Fi (802.11) | ~100 m | Alto | Alta | No apta: requiere energía de red y no alcanza distancias rurales |
| Zigbee (802.15.4) | ~100 m | Bajo | Media | Parcial: alcance insuficiente entre puntos |
| LoRa | 2–15 km | Muy bajo | Baja | Apta: alcance kilométrico y consumo compatible con alimentación autónoma |

Se selecciona LoRa en banda ISM de 915 MHz, de uso libre en Colombia según la reglamentación de espectro vigente [VERIFICAR: citar la resolución de la ANE correspondiente].

La elección se sustenta en las restricciones identificadas en la sección 1.4: los nodos operan con alimentación autónoma y las distancias entre puntos y sitio de agregación son del orden de kilómetros. La baja tasa de datos de LoRa no representa limitación, dado que el volumen por nodo es de unas pocas decenas de bytes cada quince minutos.

## 3.2 Abstracción del enlace de campo en la simulación

Cisco Packet Tracer no implementa LoRa ni ninguna tecnología LPWAN. El enlace entre nodos y gateway se representa mediante Wi-Fi con autenticación WPA2-PSK.

La abstracción conserva las propiedades relevantes para el diseño de conectividad, a saber, la existencia de un enlace inalámbrico compartido entre varios nodos y un punto de agregación, el direccionamiento de los nodos dentro de una red de campo común y la necesidad de cifrado en el tramo radiado. Omite únicamente las características de capa física propias de LoRa: alcance, modulación de espectro ensanchado y ciclo de trabajo.

## 3.3 Backhaul: gateway a plataforma

El diseño emplea dos tecnologías de backhaul distintas, seleccionadas según la ubicación de cada gateway.

| Sitio | Tecnología | Razón |
|---|---|---|
| Cajicá (Zona A) | Fibra óptica de proveedor local | Casco urbano con cobertura de operadores de acceso fijo |
| Cogua (Zona B) | Red celular 4G | Zona rural sin infraestructura de acceso fijo |

Packet Tracer no dispone de interfaces celulares para equipos de enrutamiento. El tramo Cogua a proveedor se representa como un enlace punto a punto con direccionamiento del espacio compartido CGNAT, que es el que un operador móvil colombiano asignaría a este gateway. La abstracción conserva la propiedad determinante para el diseño, que es la imposibilidad de alcanzar al gateway de forma entrante.

## 3.4 Protocolo de aplicación: MQTT

MQTT es un protocolo de mensajería de publicación y suscripción, estandarizado como ISO/IEC 20922 y mantenido por OASIS. Opera sobre TCP en el puerto 1883.

### 3.4.1 Por qué MQTT y no una alternativa basada en consulta

La justificación no reside únicamente en la eficiencia del protocolo, sino en una restricción estructural del despliegue.

El gateway de Zona B accede a internet mediante red celular. Los operadores móviles en Colombia asignan a sus suscriptores direcciones del espacio compartido CGNAT definido en el RFC 6598, no direcciones públicas enrutables. Un equipo en esas condiciones no puede recibir conexiones entrantes: no existe forma de que un tercero en internet abra una sesión hacia él.

En consecuencia, toda arquitectura en la que la plataforma consulte a los dispositivos de campo es inviable en este despliegue. Esto descarta el sondeo HTTP contra el gateway, la exposición de un servidor CoAP en el nodo y cualquier esquema de gestión basado en consulta entrante.

MQTT resuelve el problema invirtiendo la dirección de establecimiento: el gateway abre una conexión saliente hacia el broker y la mantiene activa mediante mensajes PINGREQ en intervalos de keepalive. Los datos viajan sobre esa sesión ya establecida. La restricción de acceso entrante deja de ser un obstáculo.

Esta afirmación se verificó experimentalmente. Ver sección 5.4 y caso de prueba correspondiente.

### 3.4.2 Otras propiedades relevantes

Más allá de la restricción de red, MQTT ofrece ventajas adicionales para este caso. El modelo publicación-suscripción desacopla productores y consumidores: el gateway publica sin conocer quién consume, y el dashboard se suscribe sin afectar al gateway. Esto permite agregar suscriptores futuros sin modificar el campo. Adicionalmente, el encabezado mínimo del protocolo lo hace adecuado para enlaces con ancho de banda limitado como la red celular de Zona B.

## 3.5 Decisión de no emplear el registro IoT nativo de la herramienta

Cisco Packet Tracer incorpora un mecanismo propio de registro de dispositivos IoT mediante Home Gateway o Registration Server. Se optó deliberadamente por no utilizarlo.

Dicho mecanismo es propietario, no corresponde a ningún estándar y no existe fuera del entorno de simulación. Una arquitectura validada sobre él no sería trasladable a un despliegue real. La solución se implementó sobre MQTT, lo que permite sustituir el broker simulado por una implementación real conservando la misma estructura de tópicos y los mismos roles.