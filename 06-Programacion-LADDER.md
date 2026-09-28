<html>
<body>
<!--StartFragment--><html><head></head><body><h1>06. Programación LADDER</h1><p>La lógica de control se desarrolló en <strong>CODESYS V3.5</strong> mediante <code inline="">PLC_PRG</code>.</p><h2>6.1 Estructura de control</h2><p>El programa utiliza:</p><ul><li><p><code inline="">BOOL</code> para señales de control, sensores, actuadores y pilotos.</p></li><li><p><code inline="">R_TRIG</code> para detectar eventos de flanco.</p></li><li><p><code inline="">CTU</code> para realizar el conteo de naranjas.</p></li><li><p><code inline="">TON</code> para controlar los tiempos de simulación y animación.</p></li><li><p><code inline="">WORD</code> para almacenar el conteo de naranjas.</p></li></ul><h2>6.2 Secuencia general</h2><pre><code class="language-text">START
  ↓
Activación del sistema
  ↓
Transporte de caja
  ↓
Detección de caja
  ↓
Transporte de naranjas
  ↓
Detección y conteo
  ↓
Condición de caja llena
  ↓
Salida de caja
  ↓
Nuevo ciclo
</code></pre><p>Las condiciones <code inline="">STOP</code> y <code inline="">EMERGENCY</code> permiten detener el funcionamiento del proceso.</p><h2>6.3 Variables principales utilizadas</h2><pre><code class="language-text">xStart          → Inicio
xStop           → Parada
xEmergency      → Emergencia
xS1_BoxPresent  → Sensor de caja
xS2_OrangeSensor → Sensor de naranjas
xSystemOn       → Estado del sistema
xBoxFull        → Caja llena
xMotorBoxes     → Motor de cajas
xMotorOranges   → Motor de naranjas
xPilotRun       → Piloto de funcionamiento
xPilotFault     → Piloto de anomalía
</code></pre><h2>6.4 Temporización</h2>
Temporizador | Función
-- | --
tBoxArrival | Control de llegada de la caja
tBoxExit | Control de salida de la caja
tOrangeInterval | Intervalo de detección de naranjas
tAnimClock | Actualización de la animación HMI

<h2>6.5 Conteo</h2><p>El conteo se realiza mediante:</p><pre><code class="language-text">fbS2Edge → fbOrangeCounter → iOrangeCount
</code></pre><p>En la implementación actual de simulación se utiliza un límite experimental de <strong>5 objetos</strong> para facilitar las pruebas del prototipo.</p><blockquote><p><strong>PENDIENTE:</strong> incorporar en la versión final la evidencia del LADDER desarrollado en CODESYS y verificar el valor definitivo utilizado para representar las 50 mandarinas por caja.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>