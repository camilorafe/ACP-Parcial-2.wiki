# 08. Prototipo físico

## 8.1 Objetivo

El prototipo físico permite demostrar la misma secuencia desarrollada en CODESYS, reemplazando la aproximación temporal por señales reales de sensores y actuadores.

La lógica LADDER es ejecutada mediante **OpenPLC sobre un Arduino UNO R3**.

## 8.2 Hardware utilizado

| Componente | Cantidad | Función |
|---|---:|---|
| Arduino UNO R3 | 1 | Controlador físico que ejecuta OpenPLC. |
| Sensor FC-51 | 2 | S1 detecta la caja y S2 detecta el paso de mandarinas. |
| L298N | 1 | Driver de potencia para los dos motores. |
| Motor DC 9 V | 2 | Un motor para cada banda transportadora. |
| Fuente externa 9 V | 1 | Alimentación de potencia de los motores. |
| Pulsadores | 3 | Start, Stop y Emergency. |
| Indicadores LED | Varios | Señalización de operación y falla. |
| Resistencias | Varias | Polarización de entradas y limitación de corriente de LEDs. |
| Protoboard y cables | — | Interconexión del sistema. |
| Bandas transportadoras | 2 | Transporte de cajas y mandarinas. |
| Embudo / guía mecánica | 1 | Guiado de las mandarinas hacia la banda. |

## 8.3 Funcionamiento físico

### Etapa 1 — Arranque

El operador presiona Start. `xSystemOn` queda habilitado y se enciende el indicador de funcionamiento.

### Etapa 2 — Posicionamiento de caja

Si S1 no detecta caja, OpenPLC activa `xMotorBoxes`. La banda avanza hasta que una caja queda posicionada frente a S1.

### Etapa 3 — Llenado

Al detectar una caja:

- se detiene la banda de cajas;
- se activa la banda de mandarinas;
- S2 detecta el paso de cada mandarina;
- `R_TRIG` evita que una detección sostenida produzca múltiples incrementos.

### Etapa 4 — Caja llena

Al alcanzar cinco detecciones:

- `xBoxFull = TRUE`;
- se detiene la banda de mandarinas;
- se activa la banda de cajas.

### Etapa 5 — Salida y nuevo ciclo

Cuando la caja abandona la zona de S1, el contador se reinicia y la banda continúa buscando la siguiente caja.

## 8.4 Control de motores

El Arduino no alimenta directamente los motores.

- D7 entrega el comando lógico del motor de cajas al L298N.
- D8 entrega el comando lógico del motor de mandarinas.
- El L298N recibe alimentación externa de 9 V.
- Los motores se conectan entre `OUT1-OUT2` y `OUT3-OUT4`.
- Arduino, L298N y fuente externa comparten GND.

El diagrama completo se encuentra en [Arquitectura de la solución](03-Arquitectura-de-la-solucion).

## 8.5 Sensores

Los FC-51 se emplean como sensores digitales de presencia:

- **S1:** instalado en la zona de llenado para indicar presencia de caja.
- **S2:** instalado al final del transporte de mandarinas para generar los eventos de conteo.

La sensibilidad de los sensores se ajusta físicamente para obtener una detección estable en la distancia utilizada por la maqueta.

## 8.6 Limitaciones del prototipo

- El sensor FC-51 detecta presencia, pero no clasifica la calidad de la mandarina.
- La selección por calidad/tamaño queda fuera de la lógica de PLC y se representa mediante el proceso previo y el guiado mecánico.
- El valor de cinco mandarinas por caja es un escalamiento de laboratorio.
- El montaje demuestra la secuencia funcional, pero no pretende reproducir las dimensiones, velocidades ni capacidad diaria de una instalación industrial.

## 8.7 Limitaciones del prototipo

- La parada de emergencia implementada es funcional para el prototipo de baja tensión y no equivale a un sistema industrial certificado de seguridad.
<img width="1600" height="900" alt="WhatsApp Image 2026-09-28 at 7 44 23 PM" src="https://github.com/user-attachments/assets/80507e75-82be-4463-ad9e-ac7372ad7649" />