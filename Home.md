# Monitoreo distribuido de disponibilidad de agua en Sabana Centro

## Componente de conectividad

Diseño y validación del componente de conectividad de un sistema IoT para
el monitoreo de nivel, temperatura y turbidez en cuatro puntos de Sabana
Centro, Cundinamarca. La solución integra una red de nodos sensores
distribuidos, dos gateways con backhaul diferenciado, una plataforma IoT
basada en MQTT y un tablero de consulta para el usuario observador.

La validación se realizó en Cisco Packet Tracer 8.2.2.

## Información del proyecto

| | |
|---|---|
| Curso | Internet de las Cosas |
| Institución | Universidad de La Sabana |
| Periodo | 2026-2 |
| Integrantes del Grupo / Autores | Santiago Escobar, Esteban Sequeda |

## Contenido

1. [Contexto y planteamiento](01-contexto)
2. [Diseño del ecosistema IoT](02-ecosistema)
3. [Tecnologías y protocolos](03-tecnologias)
4. [Arquitectura MQTT](04-mqtt)
5. [Direccionamiento y enrutamiento](05-direccionamiento)
6. [Validación en Packet Tracer](06-validacion)
7. [Hallazgos sobre la implementación de referencia](07-hallazgos)
8. [Dificultades encontradas y soluciones](08-dificultades)
9. [Conclusiones y trabajo futuro](09-conclusiones)
10. [Referencias y declaración de uso de IA](10-referencias)
11. [Acta de reunión y roles](11-acta)

## Entregables

| Entregable | Ubicación |
|---|---|
| Video de sustentación | [ENLACE] |
| Archivo de simulación | `SabanaAgua_v6_pruebas.pkt` |

## Resumen de la solución

El sistema cubre cuatro puntos de monitoreo agrupados en dos zonas. La Zona
A atiende crecientes en la cuenca urbana de Chía y Cajicá, con salida a
internet por fibra. La Zona B atiende abastecimiento en zona rural, en el
embalse del Neusa y la bocatoma de Zipaquirá, con salida por red celular.

Los nodos sensores transmiten por radio de corto alcance hacia el gateway
de su zona, que agrega las lecturas y las publica mediante MQTT hacia un
broker alojado en la plataforma. El tablero de consulta recibe la
información suscribiéndose a la jerarquía de tópicos correspondiente.

La elección de MQTT responde a una restricción verificada del despliegue:
el gateway rural opera bajo direccionamiento CGNAT y no admite conexiones
entrantes, lo que descarta cualquier arquitectura basada en consulta desde
la plataforma hacia los dispositivos de campo.