# 2. Diseño del ecosistema IoT

## 2.1 Componentes del ecosistema

| Componente | Elemento en la solución | Función |
|---|---|---|
| Dispositivos (nodos sensores) | ND-CHIA-01, ND-CAJI-01, ND-COGU-01, ND-ZIPA-01 | Captura de nivel, temperatura y turbidez |
| Red de captura | Enlace de radio de corto alcance por zona | Transporte nodo a gateway |
| Gateway | GW-A (Cajicá), GW-B (Cogua) | Agregación, conversión de protocolo y publicación |
| Conectividad a internet | Fibra en zona A, celular en zona B | Transporte gateway a plataforma |
| Plataforma IoT | PLAT-BROKER | Broker MQTT, distribución de mensajes |
| Usuario observador | DASH-01 | Suscriptor y tablero de consulta |

<img src="https://github.com/user-attachments/assets/9117f3da-58f9-4570-8e5b-2c95eb37d5e9" width="700" alt="Topología Zona A — Cajicá/Chía"/>

*Figura 1. Topología Zona A — Cajicá/Chía (Cuenca Urbana)*

<img src="https://github.com/user-attachments/assets/023499e9-2456-46b5-8bec-425615534e51" width="700" alt="Topología Zona B - Cogua/Zipaquirá"/>

*Figura 2. Topología Zona B - Cogua/Zipaquirá (Zona Rural)*

<img src="https://github.com/user-attachments/assets/d6b78255-f765-4496-aba9-cb14528306bf" width="700" alt="Topología Plataforma IoT"/>

*Figura 3. Topología Plataforma IoT*


## 2.2 Topología general

El sistema se organiza en dos zonas geográficas independientes que convergen en una única plataforma.

<img src="https://github.com/user-attachments/assets/34ada3d1-1d01-4a50-8777-1c888e2333fd" width="700" alt="Topología General"/>

*Figura 4. Topología General*

## 2.3 Justificación de la división en dos zonas

La separación en dos zonas con gateways independientes responde a dos razones.

La primera es de cobertura. Las distancias entre Chía y Cogua superan ampliamente el alcance de cualquier tecnología de radio de corto alcance, por lo que un único gateway no puede atender los cuatro puntos.

La segunda es de disponibilidad. Con gateways y enlaces de backhaul independientes, la pérdida de conectividad en un sitio no interrumpe el reporte del otro. El sistema degrada parcialmente en lugar de fallar por completo.

## 2.4 Inventario de dispositivos

| Nombre | Referencia | Zona | Función |
|---|---|---|---|
| ND-CHIA-01 | MCU-PT | A | Nodo sensor |
| ND-CAJI-01 | MCU-PT | A | Nodo sensor |
| AP-CAJICA | Access Point-PT | A | Punto de acceso de campo |
| SW-CAJICA | 2960-24TT | A | Conmutación de sitio |
| GW-A | SBC-PT | A | Gateway y publicador MQTT |
| R-CAJICA | ISR 2911 | A | Enrutamiento y NAT de sitio |
| ND-COGU-01 | MCU-PT | B | Nodo sensor |
| ND-ZIPA-01 | MCU-PT | B | Nodo sensor |
| AP-COGUA | Access Point-PT | B | Punto de acceso de campo |
| SW-COGUA | 2960-24TT | B | Conmutación de sitio |
| GW-B | SBC-PT | B | Gateway y publicador MQTT |
| R-COGUA | ISR 2911 | B | Enrutamiento y NAT de sitio |
| R-ISP | ISR 2911 | - | Proveedor de servicio, interconexión |
| SW-PLAT | 2960-24TT | - | Conmutación de plataforma |
| PLAT-BROKER | SBC-PT | - | Broker MQTT |
| DASH-01 | SBC-PT | - | Suscriptor y tablero |

## 2.5 Composición del nodo sensor

Los cuatro nodos son idénticos. La homogeneidad de la flota es una decisión deliberada: un único modelo de nodo implica un solo firmware que mantener, un solo repuesto que trasladar a campo y un único procedimiento de instalación.

Cada nodo integra tres sensores conectados por entrada analógica, ya que las tres variables monitoreadas son magnitudes continuas y no estados binarios.

| Variable | Sensor del prototipo físico | Representación en simulación | Tópico |
|---|---|---|---|
| Nivel de agua | AJ-SR04M (ultrasónico) | Water Sensor | .../nivel |
| Temperatura | BME280 | Temperature Sensor | .../temp |
| Turbidez | TCS230 (color y luz) | Photo Sensor | .../turbidez |

La correspondencia de turbidez merece justificación. La turbidez se determina ópticamente: un turbidímetro mide la atenuación o dispersión de la luz al atravesar la muestra, de modo que a mayor cantidad de sólidos suspendidos, menor transmisión lumínica. El TCS230 del prototipo físico es un sensor de luz y color, y el Photo Sensor de la herramienta de simulación mide intensidad lumínica. Los tres responden al mismo principio físico.

Las componentes de presión y humedad del BME280 no tienen equivalente en la librería de la herramienta y no se modelaron.

Los sensores en simulación son representativos. La validación del componente de captura se realizó con hardware real en el Challenge #1; esta entrega valida el componente de conectividad.

<img src="https://github.com/user-attachments/assets/3ca0f843-2657-4e8a-a3f2-8e39654e25c6" width="700" alt="Nodos conectados a los sensores Zona A"/>

*Figura 5. Nodos conectados a los sensores Zona A*