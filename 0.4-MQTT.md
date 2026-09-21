
La jerarquía no es descriptiva sino funcional: habilita suscripciones selectivas mediante comodines.

| Suscripción | Resultado | Destinatario típico |
|---|---|---|
| sabanacentro/# | Todo el sistema | Tablero central |
| sabanacentro/B/# | Solo la zona de abastecimiento | Empresa de acueducto de Cogua |
| sabanacentro/+/+/+/nivel | Solo niveles de todos los puntos | Sistema de alerta de crecientes |
| sabanacentro/+/+/+/estado | Solo disponibilidad de equipos | Equipo de mantenimiento |

Una nomenclatura plana no permitiría ninguna de estas consultas sin suscribirse a la totalidad del tráfico y filtrar en el cliente.

El broker traduce internamente cada tópico de suscripción a una expresión regular, donde el comodín de un nivel corresponde a un segmento cualquiera y el comodín multinivel a todo el resto de la ruta.

## 4.4 Calidad de servicio por tipo de mensaje

No todos los mensajes del sistema tienen los mismos requisitos de entrega. Asignar el mismo nivel de servicio a todos implicaría pagar confiabilidad innecesaria en unos casos y quedarse corto en otros.

| Tópico | Naturaleza | QoS | Retain | Frecuencia |
|---|---|---|---|---|
| .../nivel | Telemetría periódica | 0 | No | Cada 15 minutos |
| .../temp | Telemetría periódica | 0 | No | Cada 15 minutos |
| .../turbidez | Telemetría periódica | 0 | No | Cada 15 minutos |
| .../alerta | Evento crítico | 1 | Sí | Al cruzar umbral |
| .../estado | Disponibilidad | 1 | Sí | Al conectar y al perder conexión |

### Justificación de cada decisión

**Telemetría en QoS 0.** El muestreo es periódico cada quince minutos. La pérdida de una muestra no altera la tendencia, dado que la siguiente llega en el intervalo siguiente. QoS 1 exigiría confirmación por cada publicación, duplicando las transmisiones: un costo injustificado sobre enlace celular tarifado por volumen y nodos de alimentación autónoma.

**Alertas en QoS 1 y no QoS 2.** Una alerta no entregada equivale a una creciente sin aviso, por lo que la confiabilidad sí se justifica. QoS 2 garantiza entrega exactamente una vez con cuatro mensajes de intercambio; QoS 1 garantiza al menos una vez con posibilidad de duplicado. En este sistema un duplicado es inocuo y una pérdida no lo es, por lo que QoS 1 es la elección adecuada.

**Retención en alerta y estado.** Un suscriptor que se conecta con posterioridad recibe de inmediato la última alerta vigente y el estado de cada equipo, sin esperar al siguiente ciclo. Sin retención, todo suscriptor nuevo inicia sin información.

**Last Will en estado.** Cada publicador declara al conectarse un mensaje que el broker publica en su nombre si la conexión se interrumpe de forma anómala. La caída de un equipo se anuncia automáticamente. Un equipo inactivo que el sistema presenta como activo es más peligroso que la ausencia del equipo, porque el operador interpreta el último valor recibido como estado actual.

Las funciones de retención y Last Will no están implementadas en el broker empleado. Ver sección 7.

## 4.5 Seguridad

El diseño aplica controles en dos tramos distintos y por razones distintas.

| Tramo | Control | Razón |
|---|---|---|
| Nodo a gateway | WPA2-PSK con AES | Único tramo radiado del sistema |
| Cliente a broker | Autenticación por usuario y contraseña | Impedir publicación no autorizada en tópicos de alerta |

Las credenciales son distintas por equipo y por sitio. El compromiso de un nodo en campo no debe otorgar acceso al resto del sistema.

El riesgo que se mitiga con la autenticación del broker no es la lectura de datos sino la inyección: un tercero podría publicar un nivel falso en un tópico de alerta y activar o suprimir una advertencia de inundación.

**Limitación reconocida:** el paquete CONNECT transporta usuario y contraseña sin cifrar, como se observa en el registro de eventos del broker. En un despliegue real este control debe complementarse con MQTT sobre TLS en el puerto 8883, no disponible en la implementación empleada.