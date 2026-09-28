<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitectura de la solución</h1><h2>CODESYS</h2><p>La simulación representa el proceso mediante una lógica LADDER controlada por tiempos.</p><pre><code class="language-text">lógica LADDER
       ↓
Entradas simuladas
       ↓
Temporizadores / contador
       ↓
Actuadores simulados
       ↓
HMI
</code></pre><p>Parámetros utilizados:</p>
Parámetro | Valor
-- | --
Llegada de caja | 8 s
Salida de caja | 4 s
Intervalo entre objetos | 7,8 s
Ciclo MainTask | 20 ms
Ciclo de visualización | 100 ms

<h2>Prototipo físico</h2><p>El montaje utiliza una <strong>Arduino R4 WiFi</strong>, sensores, actuadores, indicadores y un driver de motores.</p><pre><code class="language-text">Sensores ──┐
Start/Stop ├──&gt; Controlador ──&gt; Driver ──&gt; Motores
Emergencia ┘         │
                     └────────────&gt; Indicadores
</code></pre><blockquote><p>El direccionamiento y correspondencia exacta de I/O queda <code inline="">PENDIENTE</code>.</p></blockquote></body></html><!--EndFragment-->
</body>
</html>