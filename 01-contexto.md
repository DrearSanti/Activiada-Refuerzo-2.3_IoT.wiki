# 1. Contexto y planteamiento

## 1.1 El reto

Como se habia mencionado anteriormente, el reto del challenge #1 es lograr crear una alerta temprana para sequias por la zona de Sabana Centro, todo esto con tecnologías IoT. En la primera entrega se utlizaron sensores los cuales principalmente median, el nivel del agua, la temperatura, la radiación y la presión. Estos valores se visualizan por medio de una LCD, esta ultima es manejada por dos pulsadores.

Con esta simulación buscamos mostrar la funcionalidad de esta primera parte de nuestro challenge a traves de Cisco Packet Tracer.

## 1.2 Continuidad con el Challenge #1

En el Challenge #1 se construyo un prototipo fisico de nodo de monitoreo basado en Arduino UNO R3, con sensor ultrasonico AJ-SR04M para nivel, BME280 para variables meteorológicas y TCS230 para turbidez, con alertas locales mediante LCD, senal sonora y LEDs tipo semáforo. Ese prototipo opera de forma autonoma y sin comunicaciones: la alerta se queda en el sitio.

Esta entrega resuelve el componente que faltaba. La misma logica de evaluacion de riesgo que ya opera en el nodo se traslada al gateway, y la alerta deja de quedarse en un LED para viajar hasta quien puede actuar sobre ella.

## 1.3 Del area al despliegue

El Challenge #1 planteo el problema a nivel de area. El diseño de conectividad exige pasar al despliegue concreto, es decir, definir en que puntos fisicos se instalan los nodos.

Las localizaciones que se utilizaron en esta simulación, no fueron escogidas de forma aleatoria. Se definió primero un criterio de despliegue:

> Cada punto debe cubrir uno de los dos modos de falla del recurso hidrico (exceso, que se manifiesta como creciente; y escasez, que se manifiesta como deficit de abastecimiento), en al menos un contexto urbano y uno rural, y debe estar dentro del alcance de un gateway compartido con al menos otro nodo.

De ese criterio se derivan cuatro puntos:

| Nodo | Ubicacion | Modo de falla | Contexto |
|---|---|---|---|
| ND-CHIA-01 | Rio Bogota, sector Puente del Comun, Chia | Creciente | Urbano |
| ND-CAJI-01 | Rio Frio, Cajica | Creciente | Urbano |
| ND-COGU-01 | Embalse del Neusa, Cogua | Escasez | Rural |
| ND-ZIPA-01 | Bocatoma / PTAP, Zipaquira | Escasez | Rural |

## 1.4 Restricciones de diseño identificadas

Antes de seleccionar tecnologías, se identificaron las condiciones del
entorno que acotan el espacio de soluciones viables. Estas restricciones no
son supuestos de diseño, sino características del territorio y de los
equipos que ninguna decisión posterior puede modificar.

**R1. Los puntos rurales carecen de infraestructura de red fija y de
energía eléctrica de red.**

El embalse del Neusa y la bocatoma de Zipaquirá se encuentran fuera del
área de cobertura de operadores de acceso fijo y sin acometida eléctrica
disponible en el sitio de instalación. Esto descarta cualquier solución
cableada y obliga a que los nodos operen con alimentación autónoma.

**R2. Las distancias entre los nodos y su sitio de agregación superan el
alcance práctico de Wi-Fi.**

Los puntos de cada zona están separados por distancias del orden de
kilómetros. Wi-Fi no alcanza esas distancias en condiciones de campo
abierto sin repetidores intermedios, que a su vez requerirían energía e
infraestructura de la que no se dispone.

**R3. La alimentación autónoma de los nodos limita el consumo admisible por
transmisión.**

El presupuesto energético de un nodo determina cuántas veces al día puede
transmitir y cuántos bytes puede enviar en cada ocasión. Esta restricción
condiciona directamente el intervalo de muestreo, el tamaño del mensaje y
el nivel de confiabilidad exigido a cada tipo de dato.

**R4. El acceso a internet en zona rural solo es viable por red celular,
que opera bajo direccionamiento compartido y no admite conexiones
entrantes.**

Los operadores móviles asignan a sus suscriptores direcciones del espacio
reservado para traducción a gran escala, no direcciones públicas
enrutables. En consecuencia, ningún equipo en internet puede establecer una
conexión hacia el gateway rural. Esta es la restricción más determinante
del diseño, porque invalida por completo cualquier arquitectura en la que
la plataforma consulte a los dispositivos de campo.

**R5. La plataforma debe ser accesible para el usuario observador desde
cualquier ubicación.**

El destinatario de la información no se encuentra en ninguno de los sitios
de monitoreo, y puede requerir consultar el estado del sistema desde
cualquier punto. La plataforma debe alojarse en internet y no dentro de la
red local de ninguna de las dos zonas.

### Trazabilidad entre restricciones y decisiones

| Restricción | Decisión de diseño resultante |
|---|---|
| R1, R2 | Enlace de campo de largo alcance y bajo consumo en lugar de Wi-Fi |
| R1, R4 | Backhaul celular en Zona B y fibra en Zona A, diferenciado por sitio |
| R3 | Muestreo cada 15 minutos, carga útil reducida y QoS diferenciado por tipo de mensaje |
| R4 | MQTT con sesión saliente persistente en lugar de arquitecturas basadas en consulta |
| R5 | Broker alojado en un segmento accesible desde internet, fuera de las redes de campo |