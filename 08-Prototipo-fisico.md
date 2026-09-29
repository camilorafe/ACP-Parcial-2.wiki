<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Prototipo físico</h1><h2>Hardware</h2><p>El prototipo utiliza:</p><ul><li><p>Arduino R4 WiFi.</p></li><li><p>Sensores de detección.</p></li><li><p>Driver de motores.</p></li><li><p>Motores/actuadores.</p></li><li><p>LEDs indicadores.</p></li><li><p>Pulsadores.</p></li><li><p>Protoboard y cableado.</p></li></ul><h2>Funcionamiento comprobado</h2>
Función | Resultado
-- | --
Start | Funciona
Stop | Funciona
Emergencia | Detiene el proceso
Detección | Detecta objetos
Límite de conteo | Detiene después de 5 objetos

<h2>Limitación</h2><p>El sistema de detección actual identifica la presencia de un objeto, pero <strong>no diferencia entre una mandarina y una caja</strong>.</p><h2>Evidencia</h2><p> Prototipo físico </p><blockquote><p>
<img width="1600" height="900" alt="WhatsApp Image 2026-09-28 at 7 44 23 PM" src="https://github.com/user-attachments/assets/80507e75-82be-4463-ad9e-ac7372ad7649" />

Diagrama de circuito 
 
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
 
    %% Botones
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
 
    %% Sensores
    A5V --> S1M
    A5V --> S2M
    AGND --> S1M
    AGND --> S2M
 
    S1M -->|OUT| D5
    S2M -->|OUT| D6
 
    %% LEDs
    D12 --> L1
    D13 --> L2
    L1 --> AGND
    L2 --> AGND
 
    %% L298N control
    D7 --> IN1
    AGND --> IN2
    D8 --> IN3
    AGND --> IN4
 
    %% Alimentación puente H
    P9 --> VS
    PG --> HGND
    AGND --> HGND
 
    %% Motores
    OUT1 --> M1
    M1 --> OUT2
 
    OUT3 --> M2
    M2 --> OUT4

Digrama logico 
 
flowchart LR
    %% Entradas
    XS["xStart"]
    XP["xStop"]
    XE["xEmergency"]
    S1["xS1_BoxPresent"]
    S2["xS2_OrangeSensor"]
    BF["xBoxFull"]
    SYS["xSystemOn"]
 
    %% Lógica de encendido del sistema
    NSTOP["NOT xStop"]
    NEMG["NOT xEmergency"]
    ANDSYS["AND"]
 
    XS --> ANDSYS
    XP --> NSTOP
    XE --> NEMG
    NSTOP --> ANDSYS
    NEMG --> ANDSYS
    ANDSYS --> SYS
 
    %% Lógica Motor Boxes
    NS1["NOT xS1_BoxPresent"]
    OR1["OR"]
    ANDBOX["AND"]
    MBOX["xMotorBoxes"]
 
    S1 --> NS1
    NS1 --> OR1
    BF --> OR1
    SYS --> ANDBOX
    OR1 --> ANDBOX
    ANDBOX --> MBOX
 
    %% Lógica Motor Oranges
    NBF["NOT xBoxFull"]
    ANDOR1["AND"]
    MORG["xMotorOranges"]
 
    BF --> NBF
    SYS --> ANDOR1
    S1 --> ANDOR1
    NBF --> ANDOR1
    ANDOR1 --> MORG
 
    %% Pilotos
    RUN["xPilotRun"]
    FAULT["xPilotFault"]
 
    SYS --> RUN
    XE --> FAULT
 
    %% Conteo
    RTRIG["R_TRIG"]
    CTU["CTU PV=5"]
    COUNT["iOrangeCount"]
    FULL["xBoxFull"]
 
    S2 --> RTRIG
    RTRIG --> CTU
    SYS --> CTU
    S1 --> CTU
    CTU --> COUNT
    CTU --> FULL