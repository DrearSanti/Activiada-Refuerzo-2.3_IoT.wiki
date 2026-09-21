# 4. Arquitectura MQTT

## 4.1 Roles

| Rol | Equipo | Funcion |
|---|---|---|
| Broker | PLAT-BROKER | Recibe publicaciones, mantiene suscripciones y distribuye mensajes |
| Publicador | GW-A, GW-B | Publican telemetria de sus nodos y estado del sitio |
| Suscriptor | DASH-01 | Recibe los mensajes de los topicos a los que se suscribe |

Ningun publicador conoce a los suscriptores ni viceversa. El unico elemento compartido es el nombre del topico. Un nuevo observador, por ejemplo una empresa de acueducto municipal, puede incorporarse suscribiendose al topico correspondiente sin que se modifique ninguna configuracion en campo.

## 4.2 Reparto de responsabilidades entre nodo y gateway

Los nodos sensores son dispositivos de clase microcontrolador, sin sistema operativo ni pila IP, alimentados de forma autonoma. Por esa razon no ejecutan un cliente MQTT: transmiten por radio de corto alcance y es el gateway quien realiza la conversion hacia MQTT.

Esta restriccion se verifico en la propia herramienta de simulacion: la implementacion del cliente MQTT requiere el entorno de escritorio del SBC, del que la placa de microcontrolador carece. El intento de ejecutar un cliente MQTT sobre un microcontrolador no es viable en el simulador por la misma razon por la que no se hace en un despliegue real.

El gateway publica ademas el estado derivado, es decir, la evaluacion de riesgo y las alertas. Esta logica es la misma que el prototipo del Challenge #1 ejecuta localmente para accionar sus LEDs de alerta.

## 4.3 Taxonomia de topicos

```
sabanacentro/{zona}/{municipio}/{nodo}/{variable}
```

Ejemplos:

```
sabanacentro/A/chia/ND-CHIA-01/nivel
sabanacentro/A/chia/ND-CHIA-01/temp
sabanacentro/A/chia/ND-CHIA-01/turbidez
sabanacentro/A/chia/ND-CHIA-01/alerta
sabanacentro/A/gw/GW-A/estado
sabanacentro/B/cogua/ND-COGU-01/nivel
```

La jerarquia no es descriptiva sino funcional: habilita suscripciones selectivas mediante comodines.

| Suscripcion | Resultado | Destinatario tipico |
|---|---|---|
| sabanacentro/# | Todo el sistema | Tablero central |
| sabanacentro/B/# | Solo la zona de abastecimiento | Empresa de acueducto de Cogua |
| sabanacentro/+/+/+/nivel | Solo niveles de todos los puntos | Sistema de alerta de crecientes |
| sabanacentro/+/+/+/estado | Solo disponibilidad de equipos | Equipo de mantenimiento |

Una nomenclatura plana no permitiria ninguna de estas consultas sin suscribirse a la totalidad del trafico y filtrar en el cliente.

El broker traduce internamente cada topico de suscripcion a una expresion regular, donde el comodin de un nivel corresponde a un segmento cualquiera y el comodin multinivel a todo el resto de la ruta.

## 4.4 Calidad de servicio por tipo de mensaje

No todos los mensajes del sistema tienen los mismos requisitos de entrega. Asignar el mismo nivel de servicio a todos implicaria pagar confiabilidad innecesaria en unos casos y quedarse corto en otros.

| Topico | Naturaleza | QoS | Retain | Frecuencia |
|---|---|---|---|---|
| .../nivel | Telemetria periodica | 0 | No | Cada 15 minutos |
| .../temp | Telemetria periodica | 0 | No | Cada 15 minutos |
| .../turbidez | Telemetria periodica | 0 | No | Cada 15 minutos |
| .../alerta | Evento critico | 1 | Si | Al cruzar umbral |
| .../estado | Disponibilidad | 1 | Si | Al conectar y al perder conexion |

### Justificacion de cada decision

Telemetria en QoS 0. El muestreo es periodico cada quince minutos. La perdida de una muestra no altera la tendencia, dado que la siguiente llega en el intervalo siguiente. QoS 1 exigiria un mensaje de confirmacion por cada publicacion, lo que duplica el numero de transmisiones. En nodos de alimentacion autonoma y sobre un enlace celular tarificado por volumen, adquirir confiabilidad que no se necesita constituye un costo injustificado.

Alertas en QoS 1. Una alerta no entregada equivale a una creciente sin aviso. Aqui la confiabilidad si se justifica.

Alertas en QoS 1 y no QoS 2. QoS 2 garantiza entrega exactamente una vez mediante un intercambio de cuatro mensajes. QoS 1 garantiza al menos una vez, con posibilidad de duplicado. En este sistema una alerta duplicada es inocua, ya que el operador observa dos veces la misma advertencia, mientras que una alerta perdida no lo es. Se prefiere el duplicado sobre la perdida, por lo que QoS 1 es la eleccion adecuada y no un compromiso intermedio.

Retencion en alerta y estado. Un suscriptor que se conecta con posterioridad a la publicacion recibiria de inmediato la ultima alerta vigente y el estado de cada equipo, sin esperar al siguiente ciclo de muestreo. Sin retencion, todo suscriptor nuevo inicia sin informacion.

Last Will en estado. Cada publicador declara, al conectarse, un mensaje que el broker debe publicar en su nombre si la conexion se interrumpe de forma anomala. De este modo la caida de un equipo se anuncia automaticamente.

La consideracion de seguridad publica que sustenta las dos ultimas decisiones: un equipo inactivo que el sistema presenta como activo es mas peligroso que la ausencia del equipo, porque el operador interpreta el ultimo valor recibido como estado actual.

Las funciones de retencion y Last Will no estan implementadas en el broker empleado. Ver seccion 7.

## 4.5 Seguridad

El diseno aplica controles en dos tramos distintos y por razones distintas.

| Tramo | Control | Razon |
|---|---|---|
| Nodo a gateway | WPA2-PSK con AES | Unico tramo radiado del sistema |
| Cliente a broker | Autenticacion por usuario y contrasena | Impedir publicacion no autorizada en topicos de alerta |

Las credenciales son distintas por equipo y por sitio. El compromiso de un nodo en campo, escenario plausible dado que los equipos permanecen sin vigilancia, no debe otorgar acceso al resto del sistema.

El riesgo que se mitiga con la autenticacion del broker no es la lectura de datos sino la inyeccion: un tercero con acceso al broker podria publicar un nivel falso en un topico de alerta y activar o suprimir una advertencia de inundacion.

Limitacion reconocida: el paquete CONNECT transporta usuario y contrasena sin cifrar, como se observa en el registro de eventos del broker. En un despliegue real este control debe complementarse con MQTT sobre TLS en el puerto 8883, no disponible en la implementacion empleada.
