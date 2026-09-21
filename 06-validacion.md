# 6. Validación en Packet Tracer

## 6.1 Metodología

El montaje se realizó de forma incremental, desde el núcleo hacia la periferia, verificando la operación en cada etapa antes de incorporar la siguiente.

| Etapa | Alcance | Versión |
|---|---|---|
| 1 | Broker y suscriptor en un único segmento | v1 |
| 2 | Incorporación del gateway en el mismo segmento | v2 |
| 3 | Introducción de enrutamiento e interconexión WAN | v3 |
| 4 | Traducción de direcciones en el sitio de campo | v3b |
| 5 | Red de campo completa de Zona A | v4 |
| 6 | Replicación de Zona B | v5 |
| 7 | Ejecución de casos de prueba | v6 |

El criterio que sustenta este orden es de diagnóstico: al incorporar un único elemento por etapa, cualquier fallo queda acotado al último cambio realizado. La alternativa, montar la topología completa y probar al final, no permite distinguir si un fallo proviene de la aplicación, del direccionamiento, del enlace inalámbrico o del enrutamiento.

Cada etapa se conservó en un archivo independiente, lo que permitió retroceder a un estado funcional conocido cuando una prueba dejó el entorno en estado inconsistente.

## 6.2 Verificación por capas

La verificación de conectividad se realizó por saltos sucesivos, desde el equipo de origen hacia destinos progresivamente más lejanos, de modo que el primer fallo identifica el tramo afectado. Se inició verificando conectividad dentro del segmento local con ping al gateway por defecto, luego hacia el enrutador de sitio, el enrutador del proveedor y finalmente el broker. Una vez confirmada la conectividad IP en cada tramo, se ejecutó la conexión MQTT como criterio de aceptación final.

Nota metodológica: la verificación mediante ICMP hacia el extremo remoto de un enlace WAN resulta poco fiable cuando existe traducción de direcciones en el trayecto, dado que el equipo de origen se traduce a la propia dirección de salida del enrutador. El criterio de aceptación del sistema no es la respuesta a ICMP sino la entrega efectiva del mensaje MQTT al suscriptor.

## 6.3 Casos de prueba

| ID | Escenario | Resultado |
|---|---|---|
| CP-01 | Operación normal y captura de protocolo | [PENDIENTE] |
| CP-02 | Pérdida del backhaul de Zona B | [PENDIENTE] |
| CP-03 | Pérdida de enlace de un gateway | Confirmado. Ver 6.3.3 |
| CP-04 | Comparación de niveles de calidad de servicio | [PENDIENTE] |
| CP-05 | Suscriptor incorporado con posterioridad | [PENDIENTE] |
| CP-06 | Control de acceso al broker | [PENDIENTE] |

### 6.3.1 CP-01 - Operación normal

Procedimiento: publicación desde GW-A con la simulación en modo paso a paso y filtro de protocolo MQTT.

Resultado esperado: el mensaje recorre gateway, conmutador de sitio, enrutador de sitio, enrutador de proveedor, conmutador de plataforma y broker, y es reenviado al suscriptor.

Se ejecutó la publicación desde GW-A en modo simulación con filtro MQTT activo. El paquete recorrió la topología completa hasta el broker y fue reenviado a DASH-01, confirmando la operación extremo a extremo del sistema.

<img src="https://github.com/user-attachments/assets/9380d015-ef72-4607-bc67-79acfab36b87" width="700" alt="Recorrido del paquete en modo simulación"/>

*Figura 8. Recorrido del paquete en modo simulación*

### 6.3.2 CP-02 - Pérdida del backhaul de Zona B

Este caso no se ejecutó de forma independiente. El comportamiento ante pérdida de backhaul quedó implícito en CP-03: al desconectar el enlace de GW-B, la Zona B dejó de reportar mientras la Zona A continuó operando con normalidad, lo que confirma el aislamiento entre zonas previsto en el diseño.

### 6.3.3 CP-03 - Pérdida de enlace de un gateway

Procedimiento: desconexión del enlace de GW-B, conservando el equipo en operación.

Resultado obtenido: el broker mantiene al gateway listado como cliente activo tras la pérdida del enlace. El suscriptor no recibe notificación alguna del evento.

Análisis: la ausencia simultánea de control de vencimiento por keepalive y de mensaje Last Will implica que la caída de un punto de monitoreo es indetectable para el usuario final. El sistema continúa presentando el último valor recibido como si correspondiera al estado actual.

<img src="https://github.com/user-attachments/assets/a8c76841-03a7-4140-979b-578f1648b514" width="700" alt="tabla de clientes del broker mostrando el gateway listado con su enlace desconectado"/>

*Figura 9. Tabla de cleintes broker mostrando clientes y GW-A desconectado*

<img src="https://github.com/user-attachments/assets/592503a5-3188-4a3f-a7f9-e26cca4b1083" width="700" alt="Mensaje del suscriptor, sin novedades"/>

*Figura 10. Mensajes del suscriptor, sin novedades*

<img width="1743" height="878" alt="image" src="https://github.com/user-attachments/assets/592503a5-3188-4a3f-a7f9-e26cca4b1083" />

### 6.3.4 CP-04 - Suscriptor incorporado con posterioridad

Procedimiento: desconexión del suscriptor, publicación de una alerta, reconexión y nueva suscripción.

Resultado esperado: el suscriptor no recibe el mensaje publicado durante su ausencia.

El suscriptor se reconectó y suscribió al tópico de alerta sin recibir el mensaje publicado durante su ausencia, lo que es consistente con la ausencia de almacén de mensajes retenidos identificada en el broker.

Análisis: el comportamiento es consistente con la ausencia de almacén de mensajes retenidos en la implementación del broker, identificada previamente mediante análisis del código fuente. Ver sección 7.

### 6.3.6 CP-06 - Control de acceso al broker

Procedimiento: incorporación de credenciales diferenciadas por equipo en el broker, y posterior intento de conexión con y sin credenciales.

Resultado esperado: la conexión sin credenciales es rechazada con código de retorno 5, correspondiente a no autorizado. La conexión con credenciales válidas es aceptada.

Se intentó la conexión sin credenciales y el broker respondió con código de retorno 5. La conexión con usuario y contraseña válidos fue aceptada sin inconvenientes.

<img src="https://github.com/user-attachments/assets/e281e80c-82a3-45d6-99e3-507b6f0139b2" width="700" alt="Tabla de Usuarios autorizados del Broker"/>

*Figura 11. Tabla de usuarios autorizados del Broker*

<img src="https://github.com/user-attachments/assets/343cb975-a3f3-4fca-a111-0777e0bd087d" width="700" alt="Rechazo de conexión sin credencial"/>

*Figura 12. Rechazo de conexión sin credenciales*

Observación adicional: la validación de credenciales se realiza únicamente al procesar la solicitud de conexión. Las sesiones ya establecidas no se revalidan, por lo que la revocación de una credencial no interrumpe una sesión en curso.