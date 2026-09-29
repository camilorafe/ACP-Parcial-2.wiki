# 03. Arquitectura de la solución

La solución está dividida en dos entornos de validación que implementan la misma secuencia funcional.

## 3.1 Arquitectura de simulación — CODESYS

En CODESYS V3.5 se implementó la lógica LADDER y una HMI que representa dinámicamente el proceso.

```text
Lógica LADDER
      ↓
Temporizadores de simulación
      ↓
Sensores simulados
      ↓
Contador y estados internos
      ↓
Actuadores simulados
      ↓
HMI
```

Los valores de referencia utilizados en la lógica de simulación son:

| Evento | Tiempo de referencia |
|---|---:|
| Llegada de caja a S1 | 3 s |
| Salida de caja llena | 2 s |
| Intervalo entre mandarinas | 1 s |

Estos tiempos no representan tiempos industriales reales; se seleccionaron para observar claramente la secuencia durante la simulación.

## 3.2 Arquitectura del prototipo físico — OpenPLC

El prototipo utiliza un **Arduino UNO R3** como plataforma compatible con OpenPLC.

```text
Pulsadores ──────┐
Sensores FC-51 ──┼──> Arduino UNO R3 / OpenPLC ──> L298N ──> Motores
                 │                 │
                 │                 └───────────────> Indicadores LED
                 └── Start / Stop / Emergency
```

Componentes principales:

- Arduino UNO R3.
- Dos sensores infrarrojos FC-51.
- Puente H L298N.
- Dos motores DC de 9 V, uno por banda.
- Fuente externa de 9 V para los motores.
- Tres pulsadores físicos: Start, Stop y Emergency.
- Indicadores luminosos.
- Protoboard y cableado.
- Dos bandas transportadoras y embudo mecánico de guiado.

## 3.3 Diagrama de circuito

```mermaid
flowchart LR
    subgraph ARD["Arduino UNO R3"]
        D2["D2 / %IX0.0<br/>Start"]
        D3["D3 / %IX0.1<br/>Stop"]
        D4["D4 / %IX0.2<br/>Emergency"]
        D5["D5 / %IX0.3<br/>S1 Box"]
        D6["D6 / %IX0.4<br/>S2 Orange"]
        D7["D7 / %QX0.0<br/>Motor Boxes"]
        D8["D8 / %QX0.1<br/>Motor Oranges"]
        D12["D12 / %QX0.2<br/>Pilot Run"]
        D13["D13 / %QX0.3<br/>Pilot Fault"]
        A5V["5 V"]
        AGND["GND"]
    end

    subgraph BTN["Pulsadores"]
        BS["START"]
        BP["STOP"]
        BE["EMERGENCY"]
        RS["10 kΩ"]
        RP["10 kΩ"]
        RE["10 kΩ"]
    end

    subgraph SEN["Sensores FC-51"]
        S1["S1<br/>Caja"]
        S2["S2<br/>Mandarina"]
    end

    subgraph HBR["Puente H L298N"]
        ENA["ENA<br/>habilitado"]
        IN1["IN1"]
        IN2["IN2"]
        OUT1["OUT1"]
        OUT2["OUT2"]
        ENB["ENB<br/>habilitado"]
        IN3["IN3"]
        IN4["IN4"]
        OUT3["OUT3"]
        OUT4["OUT4"]
        VS["VS / borne 12V<br/>alimentado con 9 V"]
        HGND["GND"]
    end

    subgraph MOT["Motores DC 9 V"]
        M1["Motor banda cajas"]
        M2["Motor banda mandarinas"]
    end

    subgraph IND["Indicadores"]
        LR["LED RUN<br/>220–330 Ω"]
        LF["LED FAULT<br/>220–330 Ω"]
    end

    subgraph PSU["Fuente externa"]
        P9["+9 V"]
        PG["0 V / GND"]
    end

    A5V --> BS
    A5V --> BP
    A5V --> BE
    BS --> D2
    BP --> D3
    BE --> D4
    D2 --> RS --> AGND
    D3 --> RP --> AGND
    D4 --> RE --> AGND

    A5V -->|VCC| S1
    AGND -->|GND| S1
    S1 -->|OUT| D5

    A5V -->|VCC| S2
    AGND -->|GND| S2
    S2 -->|OUT| D6

    D7 --> IN1
    AGND --> IN2
    ENA --> OUT1
    IN1 --> OUT1
    IN2 --> OUT2
    OUT1 --> M1 --> OUT2

    D8 --> IN3
    AGND --> IN4
    ENB --> OUT3
    IN3 --> OUT3
    IN4 --> OUT4
    OUT3 --> M2 --> OUT4

    D12 --> LR --> AGND
    D13 --> LF --> AGND

    P9 --> VS
    PG --> HGND
    AGND --> HGND
```

### Consideraciones del circuito

- Los motores se conectan entre `OUT1-OUT2` y `OUT3-OUT4`; ninguno de sus terminales se conecta directamente a GND.
- La fuente externa alimenta la etapa de potencia del L298N.
- El GND del Arduino, el GND del L298N y el negativo de la fuente comparten una referencia común.
- Los GPIO del Arduino únicamente entregan señales de control al driver; no suministran la corriente de los motores.
- Los sensores FC-51 se alimentan desde 5 V y entregan una señal digital a D5 y D6.
- La polaridad lógica de los sensores se verificó durante las pruebas para que el estado usado por el programa represente correctamente la detección.