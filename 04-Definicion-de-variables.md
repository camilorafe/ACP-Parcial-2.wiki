<html>
<body>
<!--StartFragment--><html><head></head><body><h1>04. Definición de variables</h1><p>Las variables implementadas en <code inline="">PLC_PRG</code> corresponden a controles del operador, sensores, variables internas, actuadores, señalización, temporizadores y variables utilizadas para la animación de la HMI.</p><h2>4.1 Variables principales</h2>
Variable | Tipo | Categoría | Descripción
-- | -- | -- | --
xStart | BOOL | Entrada | Inicio del proceso
xStop | BOOL | Entrada | Detención normal del proceso
xEmergency | BOOL | Entrada | Parada de emergencia
xS1_BoxPresent | BOOL | Entrada | Detección de presencia de caja
xS2_OrangeSensor | BOOL | Entrada | Detección de naranja
xSystemOn | BOOL | Interna | Estado general de funcionamiento
xBoxFull | BOOL | Interna | Indica condición de caja llena
xMotorBoxes | BOOL | Salida | Control del motor de cajas
xMotorOranges | BOOL | Salida | Control del motor de naranjas
xPilotRun | BOOL | Salida | Piloto indicador de funcionamiento
xPilotFault | BOOL | Salida | Piloto indicador de anomalía

<blockquote><p><strong>Nota:</strong> Las direcciones físicas de entradas y salidas del prototipo se documentarán cuando se consolide el cableado final.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>