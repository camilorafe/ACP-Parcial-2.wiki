# 06. Programación LADDER

La estrategia de control se desarrolló en lenguaje LADDER. Se mantuvo una lógica común entre CODESYS y OpenPLC, separando únicamente las redes que simulan sensores mediante temporizadores.

## 6.1 Elementos utilizados

- `BOOL` para entradas, salidas y estados internos.
- Bobinas `SET` y `RESET` para memorizar el estado del sistema.
- `R_TRIG` para generar un único pulso de conteo por activación de S2.
- `CTU` para contar las mandarinas.
- `TON` para la aproximación controlada por tiempo en CODESYS.
- Variables enteras para conteo y animación.

## 6.2 Redes principales

| Red | Función | Descripción |
|---:|---|---|
| 1 | Arranque | `xStart`, junto con las condiciones de Stop y Emergency, realiza `SET` de `xSystemOn`. |
| 2 | Stop | Al activar `xStop` se realiza `RESET` de `xSystemOn`. |
| 3 | Emergency | Al activar `xEmergency` se realiza `RESET` de `xSystemOn`. |
| 4 | Detección de flanco | `xS2_OrangeSensor` alimenta `fbS2Edge (R_TRIG)`. |
| 5 | Conteo | `fbOrangeCounter (CTU)` incrementa una vez por pulso de S2 mientras exista una caja y el sistema esté habilitado. |
| 6 | Motor de cajas | Activa la banda de cajas cuando no hay caja en S1 o cuando la caja está llena. |
| 7 | Motor de mandarinas | Activa la banda de mandarinas únicamente si existe caja y todavía no está llena. |
| 8 | Piloto RUN | `xPilotRun` refleja `xSystemOn`. |
| 9 | Piloto FAULT | `xPilotFault` refleja la condición `xEmergency`. |


## 6.3 Diagrama lógico equivalente

```mermaid
flowchart LR
    SYS["xSystemOn"]
    S1["xS1_BoxPresent"]
    BF["xBoxFull"]
    S2["xS2_OrangeSensor"]
    EMG["xEmergency"]

    N1["NOT"]
    N2["NOT"]
    ORB["OR"]
    ANDB["AND"]
    ANDO["AND"]

    S1 --> N1
    N1 --> ORB
    BF --> ORB
    SYS --> ANDB
    ORB --> ANDB
    ANDB --> MB["xMotorBoxes"]

    BF --> N2
    SYS --> ANDO
    S1 --> ANDO
    N2 --> ANDO
    ANDO --> MO["xMotorOranges"]

    S2 --> RT["R_TRIG"]
    RT --> CTU["CTU<br/>PV = 5"]
    SYS --> CTU
    S1 --> CTU
    CTU --> CNT["iOrangeCount"]
    CTU --> BF

    SYS --> RUN["xPilotRun"]
    EMG --> FAULT["xPilotFault"]
```

## 6.5¿4 Redes exclusivas de simulación CODESYS

Para cumplir con la aproximación controlada por tiempo, CODESYS incluye redes adicionales:

| Red | Función |
|---:|---|
| 10 | Ejecuta `tBoxArrival` cuando la banda de cajas busca una caja. |
| 11 | Al cumplirse el tiempo de llegada, simula `xS1_BoxPresent = TRUE`. |
| 12 | Ejecuta `tBoxExit` cuando una caja llena está siendo retirada. |
| 13 | Al cumplirse la salida, simula `xS1_BoxPresent = FALSE`. |
| 14 | Ejecuta `tOrangeInterval` mientras la banda de mandarinas está activa. |
| 15 | Genera el pulso simulado de S2 para el conteo. |

Estas redes **no se utilizan en el prototipo físico**, porque OpenPLC recibe directamente las señales de los sensores FC-51.

## 6.6 Escalamiento del contador

El bloque `CTU` se configuró con:

```text
PV = 5
```

Al alcanzar el valor 5, `Q` activa `xBoxFull`. Esto no apaga todo el sistema: cambia la etapa del proceso, deteniendo la banda de mandarinas y habilitando la banda de cajas para retirar la caja llena.