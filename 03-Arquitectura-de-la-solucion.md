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
</code></pre><blockquote><p></p></blockquote></body></html><!--EndFragment-->
</body>
</html>

# 03. Arquitectura de la solución

La solución integra el sistema de control, sensores, actuadores e indicadores mediante un Arduino UNO R3 y un puente H L298N.

## 3.1 Diagrama de circuito

```mermaid
flowchart LR
    subgraph ARD["Arduino UNO R3"]
        D2["D2 - Start"]
        D3["D3 - Stop"]
        D4["D4 - Emergency"]
        D5["D5 - S1"]
        D6["D6 - S2"]
        D7["D7 - Motor Boxes"]
        D8["D8 - Motor Oranges"]
        D12["D12 - Pilot Run"]
        D13["D13 - Pilot Fault"]
        A5V["5V"]
        AGND["GND"]
    end

    subgraph BTN["Botones"]
        B1["Botón Start"]
        B2["Botón Stop"]
        B3["Botón Emergency"]
        R1["10kΩ"]
        R2["10kΩ"]
        R3["10kΩ"]
    end

    subgraph SEN["Sensores FC-51"]
        S1M["FC-51 S1"]
        S2M["FC-51 S2"]
    end

    subgraph LEDS["Indicadores"]
        L1["LED Run + 220Ω"]
        L2["LED Fault + 220Ω"]
    end

    subgraph HBR["Puente H L298N"]
        IN1["IN1"]
        IN2["IN2"]
        IN3["IN3"]
        IN4["IN4"]
        ENA["ENA (jumper ON)"]
        ENB["ENB (jumper ON)"]
        OUT1["OUT1"]
        OUT2["OUT2"]
        OUT3["OUT3"]
        OUT4["OUT4"]
        VS["12V / VS"]
        HGND["GND"]
    end

    subgraph MOT["Motores"]
        M1["Motor banda cajas 9V"]
        M2["Motor banda frutas 9V"]
    end

    subgraph PSU["Fuente externa 9V"]
        P9["+9V"]
        PG["GND"]
    end

    A5V --> B1
    A5V --> B2
    A5V --> B3

    B1 --> D2
    B2 --> D3
    B3 --> D4

    D2 --> R1
    D3 --> R2
    D4 --> R3

    R1 --> AGND
    R2 --> AGND
    R3 --> AGND

    A5V --> S1M
    A5V --> S2M
    AGND --> S1M
    AGND --> S2M

    S1M -->|OUT| D5
    S2M -->|OUT| D6

    D12 --> L1
    D13 --> L2
    L1 --> AGND
    L2 --> AGND

    D7 --> IN1
    AGND --> IN2
    D8 --> IN3
    AGND --> IN4

    P9 --> VS
    PG --> HGND
    AGND --> HGND

    OUT1 --> M1
    M1 --> OUT2

    OUT3 --> M2
    M2 --> OUT4