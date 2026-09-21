# 2. Diseno del ecosistema IoT

## 2.1 Componentes del ecosistema

| Componente | Elemento en la solucion | Funcion |
|---|---|---|
| Dispositivos (nodos sensores) | ND-CHIA-01, ND-CAJI-01, ND-COGU-01, ND-ZIPA-01 | Captura de nivel, temperatura y turbidez |
| Red de captura | Enlace de radio de corto alcance por zona | Transporte nodo a gateway |
| Gateway | GW-A (Cajica), GW-B (Cogua) | Agregacion, conversion de protocolo y publicacion |
| Conectividad a internet | Fibra en zona A, celular en zona B | Transporte gateway a plataforma |
| Plataforma IoT | PLAT-BROKER | Broker MQTT, distribucion de mensajes |
| Usuario observador | DASH-01 | Suscriptor y tablero de consulta |

[IMAGEN 2.1: diagrama del ecosistema IoT. Es la figura principal de la wiki. Puede ser la captura de la topologia de Packet Tracer con los tres recuadros de zona rotulados, o un diagrama redibujado.]

<img src="https://github.com/user-attachments/assets/9117f3da-58f9-4570-8e5b-2c95eb37d5e9" width="700" alt="Topología Zona A — Cajicá/Chía"/>

*Figura 1. Topología Zona A — Cajicá/Chía (Cuenca Urbana)*

<img src="src="https://github.com/user-attachments/assets/023499e9-2456-46b5-8bec-425615534e51" width="700" alt="Topología Zona B - Cogua/Zipaquirá"/>

*Figura 2. Topología Zona B - Cogua/Zipaquirá (Zona Rural)*
<img width="1422" height="402" alt="image" src="https://github.com/user-attachments/assets/023499e9-2456-46b5-8bec-425615534e51" />


## 2.2 Topologia general

El sistema se organiza en dos zonas geograficas independientes que convergen en una unica plataforma.

```
ZONA A - Cuenca urbana (Chia / Cajica)
  ND-CHIA-01 --+
               +-- (radio) -- AP-CAJICA --+
  ND-CAJI-01 --+                          +-- SW-CAJICA -- R-CAJICA --+
                                 GW-A ----+                           |
                                                                      | Fibra
ZONA B - Abastecimiento rural (Cogua / Zipaquira)                     |
  ND-COGU-01 --+                                                      |
               +-- (radio) -- AP-COGUA ---+                           |
  ND-ZIPA-01 --+                          +-- SW-COGUA -- R-COGUA --+ |
                                 GW-B ----+                         | |
                                                            Celular | |
PLATAFORMA IoT                                                      v v
  PLAT-BROKER --+                                                  R-ISP
                +-- SW-PLAT ----------------------------------------+
  DASH-01 ------+
```

## 2.3 Justificacion de la division en dos zonas

La separacion en dos zonas con gateways independientes responde a dos razones.

La primera es de cobertura. Las distancias entre Chia y Cogua superan ampliamente el alcance de cualquier tecnologia de radio de corto alcance, por lo que un unico gateway no puede atender los cuatro puntos.

La segunda es de disponibilidad. Con gateways y enlaces de backhaul independientes, la perdida de conectividad en un sitio no interrumpe el reporte del otro. El sistema degrada parcialmente en lugar de fallar por completo.

## 2.4 Inventario de dispositivos

| Nombre | Referencia | Zona | Funcion |
|---|---|---|---|
| ND-CHIA-01 | MCU-PT | A | Nodo sensor |
| ND-CAJI-01 | MCU-PT | A | Nodo sensor |
| AP-CAJICA | Access Point-PT | A | Punto de acceso de campo |
| SW-CAJICA | 2960-24TT | A | Conmutacion de sitio |
| GW-A | SBC-PT | A | Gateway y publicador MQTT |
| R-CAJICA | ISR 2911 | A | Enrutamiento y NAT de sitio |
| ND-COGU-01 | MCU-PT | B | Nodo sensor |
| ND-ZIPA-01 | MCU-PT | B | Nodo sensor |
| AP-COGUA | Access Point-PT | B | Punto de acceso de campo |
| SW-COGUA | 2960-24TT | B | Conmutacion de sitio |
| GW-B | SBC-PT | B | Gateway y publicador MQTT |
| R-COGUA | ISR 2911 | B | Enrutamiento y NAT de sitio |
| R-ISP | ISR 2911 | - | Proveedor de servicio, interconexion |
| SW-PLAT | 2960-24TT | - | Conmutacion de plataforma |
| PLAT-BROKER | SBC-PT | - | Broker MQTT |
| DASH-01 | SBC-PT | - | Suscriptor y tablero |

## 2.5 Composicion del nodo sensor

Los cuatro nodos son identicos. La homogeneidad de la flota es una decision deliberada: un unico modelo de nodo implica un solo firmware que mantener, un solo repuesto que trasladar a campo y un unico procedimiento de instalacion.

Cada nodo integra tres sensores conectados por entrada analogica, ya que las tres variables monitoreadas son magnitudes continuas y no estados binarios.

| Variable | Sensor del prototipo fisico | Representacion en simulacion | Topico |
|---|---|---|---|
| Nivel de agua | AJ-SR04M (ultrasonico) | Water Sensor | .../nivel |
| Temperatura | BME280 | Temperature Sensor | .../temp |
| Turbidez | TCS230 (color y luz) | Photo Sensor | .../turbidez |

La correspondencia de turbidez merece justificacion. La turbidez se determina opticamente: un turbidimetro mide la atenuacion o dispersion de la luz al atravesar la muestra, de modo que a mayor cantidad de solidos suspendidos, menor transmision luminica. El TCS230 del prototipo fisico es un sensor de luz y color, y el Photo Sensor de la herramienta de simulacion mide intensidad luminica. Los tres responden al mismo principio fisico.

Las componentes de presion y humedad del BME280 no tienen equivalente en la libreria de la herramienta y no se modelaron.

Los sensores en simulacion son representativos. La validacion del componente de captura se realizo con hardware real en el Challenge #1; esta entrega valida el componente de conectividad.

[IMAGEN 2.2: captura de un nodo con sus tres sensores conectados.]
