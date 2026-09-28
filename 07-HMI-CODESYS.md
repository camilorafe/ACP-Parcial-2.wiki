<html>
<body>
<!--StartFragment--><html><head></head><body><h1>07. HMI CODESYS</h1><p>La HMI permite visualizar el estado del proceso y representar gráficamente el movimiento de las cajas y las naranjas.</p><h2>7.1 Variables utilizadas para animación</h2>
Variable | Función en HMI
-- | --
iBoxAnimX | Movimiento horizontal de la caja
iOrangeAnimX | Movimiento horizontal de la naranja
iOrangeAnimY | Ajuste vertical de la naranja
xOrangeVisible | Mostrar u ocultar la naranja
xAnimPulse | Actualización del movimiento
tAnimClock | Temporización de la animación

<h2>7.2 Elementos visualizados</h2><p>La interfaz representa:</p><ul><li><p>Estado de inicio y parada.</p></li><li><p>Estado de emergencia.</p></li><li><p>Presencia de caja.</p></li><li><p>Detección de naranjas.</p></li><li><p>Movimiento de caja.</p></li><li><p>Movimiento de naranjas.</p></li><li><p>Estado de los motores.</p></li><li><p>Piloto de funcionamiento.</p></li><li><p>Piloto de anomalía.</p></li><li><p>Conteo de naranjas.</p></li></ul><h2>7.3 Relación HMI–PLC</h2><p>La HMI utiliza directamente las variables de <code inline="">PLC_PRG</code> para representar el estado actual del proceso.</p><pre><code class="language-text">Sensores / controles
        ↓
     PLC_PRG
        ↓
Variables de proceso
        ↓
       HMI
        ↓
Animaciones e indicadores
</code></pre><blockquote><p></p></blockquote></body></html><!--EndFragment-->
</body>
<img width="822" height="467" alt="image" src="https://github.com/user-attachments/assets/7476b991-3411-4a5f-bc05-2b0dbdc10aed" />

</html>