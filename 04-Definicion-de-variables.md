# 04. Definición de variables

La solución utiliza variables comunes para la secuencia de control y variables adicionales exclusivas de la simulación y la HMI.

## 4.1 Variables principales de control

| Variable | Atributo | Tipo | Dirección física OpenPLC | Descripción |
|---|---|---|---|---|
| `xStart` | Entrada | BOOL | `%IX0.0` — D2 | Pulsador de inicio. |
| `xStop` | Entrada | BOOL | `%IX0.1` — D3 | Pulsador de parada normal. |
| `xEmergency` | Entrada | BOOL | `%IX0.2` — D4 | Pulsador de emergencia. |
| `xS1_BoxPresent` | Entrada | BOOL | `%IX0.3` — D5 | Estado lógico del sensor de presencia de caja. |
| `xS2_OrangeSensor` | Entrada | BOOL | `%IX0.4` — D6 | Evento de detección de mandarina. |
| `xSystemOn` | Relay interno | BOOL | — | Memoria del estado habilitado del sistema. |
| `xBoxFull` | Relay interno | BOOL | — | Indica que el conteo alcanzó el valor programado. |
| `xMotorBoxes` | Salida | BOOL | `%QX0.0` — D7 | Comando para el motor de la banda de cajas. |
| `xMotorOranges` | Salida | BOOL | `%QX0.1` — D8 | Comando para el motor de la banda de mandarinas. |
| `xPilotRun` | Salida | BOOL | `%QX0.2` — D12 | Indicador de sistema en funcionamiento. |
| `xPilotFault` | Salida | BOOL | `%QX0.3` — D13 | Indicador de emergencia/anomalía. |
| `fbS2Edge` | Función | R_TRIG | — | Detecta el flanco de activación del sensor S2 y genera un pulso por objeto. |
| `fbOrangeCounter` | Contador | CTU | — | Cuenta mandarinas hasta el valor `PV`. |
| `iOrangeCount` | Contador/valor | WORD en CODESYS / INT en OpenPLC | — | Valor actual del contador. |

## 4.2 Variables de simulación en CODESYS

Estas variables se utilizan únicamente para reemplazar eventos físicos por eventos temporizados durante la simulación.

| Variable | Atributo | Tipo | Descripción |
|---|---|---|---|
| `tBoxArrival` | Tiempo | TON | Simula el tiempo requerido para que una caja alcance S1. |
| `tBoxExit` | Tiempo | TON | Simula el tiempo requerido para que la caja llena abandone S1. |
| `tOrangeInterval` | Tiempo | TON | Genera el intervalo entre detecciones consecutivas de mandarinas. |
| `tBoxArrivalET` | Tiempo | TIME | Tiempo transcurrido de `tBoxArrival`. |
| `tBoxExitET` | Tiempo | TIME | Tiempo transcurrido de `tBoxExit`. |
| `tOrangeIntervalET` | Tiempo | TIME | Tiempo transcurrido de `tOrangeInterval`. |

## 4.3 Variables de animación de la HMI

| Variable | Tipo | Función |
|---|---|---|
| `iBoxAnimX` | INT | Posición horizontal de la caja. |
| `iOrangeAnimX` | INT | Posición horizontal de la mandarina. |
| `iOrangeAnimY` | INT | Posición vertical de la mandarina. |
| `xOrangeVisible` | BOOL | Control de visibilidad de la mandarina. |
| `xAnimPulse` | BOOL | Pulso utilizado para actualizar la animación. |
| `tAnimClock` | TON | Temporización de la animación. |
| `tAnimClockET` | TIME | Tiempo transcurrido del reloj de animación. |

## 4.4 Relación entre I/O y hardware

| Señal | Pin | Elemento físico |
|---|---:|---|
| Start | D2 | Pulsador Start |
| Stop | D3 | Pulsador Stop |
| Emergency | D4 | Pulsador Emergency |
| S1 | D5 | FC-51 de presencia de caja |
| S2 | D6 | FC-51 de conteo |
| Motor Boxes | D7 | Entrada de control del canal A del L298N |
| Motor Oranges | D8 | Entrada de control del canal B del L298N |
| Pilot Run | D12 | Indicador luminoso de operación |
| Pilot Fault | D13 | Indicador luminoso de emergencia |