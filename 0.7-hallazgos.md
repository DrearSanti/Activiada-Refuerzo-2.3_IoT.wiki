# 7. Hallazgos sobre la implementacion de referencia

Esta seccion documenta desviaciones identificadas entre la implementacion de MQTT incluida en Cisco Packet Tracer y la especificacion del protocolo. Cada hallazgo se sustenta en el analisis del codigo fuente de los proyectos MQTT Broker y MQTT Client, y en verificacion experimental durante los casos de prueba.

## 7.1 Ausencia de almacen de mensajes retenidos

El cliente fija de forma invariable el indicador de retencion en cero al construir el mensaje de publicacion, sin exponer parametro alguno que permita modificarlo.

El broker copia dicho indicador al reenviar el mensaje a los suscriptores, pero no mantiene estructura alguna de almacenamiento de mensajes retenidos, y al procesar una solicitud de suscripcion responde con la confirmacion correspondiente sin entregar al nuevo suscriptor el ultimo mensaje publicado en el topico.

Consecuencia: la funcion de retencion prevista en el diseno de la seccion 4.4 no es realizable sobre esta implementacion. Un suscriptor que se incorpore al sistema no dispone de informacion hasta el siguiente ciclo de publicacion.

Verificado experimentalmente en CP-05.

## 7.2 Ausencia de control de vencimiento por keepalive

El broker responde a los mensajes PINGREQ con el PINGRESP correspondiente, pero no registra el instante de la ultima comunicacion de cada cliente ni dispone de temporizador alguno que evalue su vigencia. La unica depuracion de clientes ocurre ante una notificacion de cambio de estado de la conexion por parte de la pila TCP.

La especificacion del protocolo establece que el broker debe considerar desconectado a un cliente que no comunique dentro de un margen de una vez y media su intervalo de keepalive declarado.

Consecuencia: un equipo que pierde su enlace de forma abrupta, escenario habitual en campo ante agotamiento de alimentacion o dano fisico, permanece indefinidamente registrado como cliente activo.

Verificado experimentalmente en CP-03.

## 7.3 Relacion entre los tres hallazgos

Los tres hallazgos se refuerzan entre si y comprometen conjuntamente la funcion de alerta temprana.

El broker no detecta que un equipo dejo de reportar, no dispone de mecanismo para anunciarlo, y el suscriptor no dispone de un ultimo estado conocido al reconectarse. En conjunto, un punto de monitoreo inoperante resulta indistinguible de un punto que reporta condiciones estables.

Aplicado al caso de uso: un embalse en condicion de desbordamiento presentaria ante el usuario observador el ultimo nivel recibido antes de la falla, sin indicacion alguna de que el dato no es vigente. En un sistema de alerta temprana esto no constituye una limitacion funcional sino un riesgo de seguridad.

## 7.4 Ausencia de sesion persistente

El cliente declara sesion limpia en cada conexion y el broker no conserva estado entre sesiones. Un suscriptor que se reconecta pierde sus suscripciones y debe restablecerlas.

Este comportamiento, combinado con la ausencia de mensajes retenidos descrita en 7.1, implica que un tablero que se reconecte queda sin informacion alguna hasta el siguiente ciclo de publicacion.

## 7.5 Credenciales sin proteccion en transito

El mensaje de conexion transporta usuario y contrasena sin cifrado, verificable en el registro de eventos del broker. La implementacion no ofrece soporte para MQTT sobre TLS.

