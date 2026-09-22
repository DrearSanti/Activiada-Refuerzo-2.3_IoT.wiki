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

1. [Contexto y planteamiento](0.1-Contexto)
2. [Diseño del ecosistema IoT](0.2-Ecosistema)
3. [Tecnologías y protocolos](0.3-TecnologÍas)
4. [Arquitectura MQTT](0.4-MQTT)
5. [Direccionamiento y enrutamiento](0.5-Direccionamiento)
6. [Validación en Packet Tracer](0.6-Validación)
7. [Hallazgos sobre la implementación de referencia](0.7-Hallazgos)
8. [Dificultades encontradas y soluciones](0.8-Dificultades)
9. [Conclusiones y trabajo futuro](0.9-Conclusiones)
10. [Referencias y declaración de uso de IA](1.0-Referencias)

## Entregables

## Entregables

| Entregable | Ubicación |
|---|---|
| Video de sustentación | https://youtu.be/xFnrnzlu-ZQ |
| Archivo de simulación | [SabanaAgua_v5_completo.pkt](https://github.com/DrearSanti/Activiada-Refuerzo-2.3_IoT/blob/main/SabanaAgua_v5_completo.pkt) |
| Actas de reuniones del proyecto | [Actas_Reuniones_Proyecto_IoT_Formato_Academico.docx](https://github.com/DrearSanti/Activiada-Refuerzo-2.3_IoT/blob/main/Actas_Reuniones_Proyecto_IoT_Formato_Academico.docx) |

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