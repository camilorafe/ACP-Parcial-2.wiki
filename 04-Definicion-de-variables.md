# 04. Definición de variables

Las variables implementadas en `PLC_PRG` incluyen señales de operación, sensores, variables internas, actuadores, pilotos, temporizadores, contador y variables utilizadas para la animación de la HMI.

## 4.1 Variables implementadas

| Variable | Tipo | Categoría | Descripción |
|---|---|---|---|
| `xStart` | BOOL | Operador | Botón de encendido |
| `xStop` | BOOL | Operador | Botón de parada |
| `xEmergency` | BOOL | Operador | Botón de emergencia |
| `xS1_BoxPresent` | BOOL | Sensor | Sensor de caja |
| `xS2_OrangeSensor` | BOOL | Sensor | Sensor de naranja |
| `xSystemOn` | BOOL | Interna | Estado interno del sistema |
| `xBoxFull` | BOOL | Interna | Estado de caja llena |
| `xMotorBoxes` | BOOL | Actuador | Motor de cajas |
| `xMotorOranges` | BOOL | Actuador | Motor de naranjas |
| `xPilotRun` | BOOL | Piloto | Luz de encendido |
| `xPilotFault` | BOOL | Piloto | Luz de emergencia |
| `fbS2Edge` | R_TRIG | Función | Detección de flanco del sensor de naranja |
| `fbOrangeCounter` | CTU | Función | Conteo de naranjas |
| `tBoxArrival` | TON | Temporizador | Temporización de llegada de caja |
| `tBoxExit` | TON | Temporizador | Temporización de salida de caja |
| `tOrangeInterval` | TON | Temporizador | Intervalo de detección de naranjas |
| `iOrangeCount` | WORD | Contador | Valor del conteo de naranjas |
| `tBoxArrivalET` | TIME | Tiempo | Tiempo transcurrido de llegada de caja |
| `tBoxExitET` | TIME | Tiempo | Tiempo transcurrido de salida de caja |
| `tOrangeIntervalET` | TIME | Tiempo | Tiempo transcurrido del intervalo de naranja |
| `tAnimClockET` | TIME | Tiempo | Tiempo transcurrido de animación |
| `iBoxAnimX` | INT | HMI | Posición horizontal de la caja |
| `xAnimPulse` | BOOL | HMI | Pulso utilizado para actualizar la animación |
| `tAnimClock` | TON | HMI | Temporización de la animación |
| `iOrangeAnimX` | INT | HMI | Posición horizontal de la naranja |
| `iOrangeAnimY` | INT | HMI | Posición vertical de la naranja |
| `xOrangeVisible` | BOOL | HMI | Control de visibilidad de la naranja |