# 05. Diagrama secuencial

El siguiente diagrama representa la secuencia utilizada tanto en la simulación como en el prototipo. La diferencia principal es el origen de las señales: en CODESYS son generadas por tiempo y en OpenPLC provienen de sensores físicos.

```mermaid
flowchart TD
    A["Sistema detenido"] -->|START| B["xSystemOn = TRUE"]
    B --> C{"¿Emergency?"}
    C -->|Sí| Z["Desactivar sistema<br/>xPilotFault = TRUE"]
    C -->|No| D{"¿Stop?"}
    D -->|Sí| Y["Desactivar sistema"]
    D -->|No| E{"¿S1 detecta caja?"}

    E -->|No| F["Encender banda de cajas"]
    F --> E

    E -->|Sí| G["Detener banda de cajas"]
    G --> H["Encender banda de mandarinas"]
    H --> I{"¿S2 detecta mandarina?"}

    I -->|No| C
    I -->|Sí| J["R_TRIG genera un pulso"]
    J --> K["CTU incrementa conteo"]
    K --> L{"¿Conteo >= 5?"}

    L -->|No| H
    L -->|Sí| M["xBoxFull = TRUE"]
    M --> N["Detener banda de mandarinas"]
    N --> O["Encender banda de cajas"]
    O --> P{"¿Caja abandonó S1?"}

    P -->|No| O
    P -->|Sí| Q["Reset del contador<br/>xBoxFull = FALSE"]
    Q --> E

    Y --> A
    Z --> A
```

## 5.1 Estados principales

| Estado | Condición | Acción |
|---|---|---|
| Sistema detenido | `xSystemOn = FALSE` | Ambos motores apagados. |
| Buscando caja | `xSystemOn = TRUE` y `S1 = FALSE` | Banda de cajas encendida. |
| Llenando caja | `S1 = TRUE` y `xBoxFull = FALSE` | Banda de cajas apagada y banda de mandarinas encendida. |
| Caja llena | `iOrangeCount >= 5` | `xBoxFull = TRUE`. |
| Retirando caja | `xBoxFull = TRUE` | Banda de mandarinas apagada y banda de cajas encendida. |
| Nuevo ciclo | S1 deja de detectar la caja | Se reinicia el contador y se busca la siguiente caja. |

> En el proceso industrial el límite esperado es 50 mandarinas por caja. El valor 5 corresponde únicamente al escalamiento utilizado para validar el prototipo.