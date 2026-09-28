# Diagrama secuencial

```mermaid
flowchart TD
    A[Inicio] --> B[Start]
    B --> C[Sistema habilitado]
    C --> D[Transporte de caja]
    D --> E[Detección de caja]
    E --> F[Transporte de mandarinas]
    F --> G[Detección y conteo]
    G --> H{¿Límite alcanzado?}
    H -- No --> F
    H -- Sí --> I[Detener alimentación]
    I --> J[Retirar caja]
    J --> D
```

## Paradas

```text
STOP ───────────────> Detener proceso

EMERGENCIA ─────────> Detener proceso + anomalía
```
