# 02. Requerimientos, criterios y restricciones de diseño

## 2.1 Matriz de cumplimiento

| ID | Requerimiento | Implementación en la solución | Estado |
|---|---|---|---|
| R1 | Utilizar PLC, sensores y actuadores. | Lógica LADDER ejecutada en CODESYS para simulación y en OpenPLC sobre Arduino UNO R3 para el prototipo; sensores FC-51 y motores DC como actuadores. | Cumple |
| R2 | Permitir al operador iniciar el proceso. | Botón Start en HMI y pulsador físico conectado a D2. | Cumple |
| R3 | Incorporar parada normal y parada de emergencia. | Stop y Emergency disponibles en HMI y mediante pulsadores físicos conectados a D3 y D4. | Cumple |
| R4 | Indicar funcionamiento y anomalías mediante pilotos. | `xPilotRun` y `xPilotFault` controlan indicadores luminosos. | Cumple |
| R5 | Mostrar en tiempo real estados de sensores y actuadores. | La HMI muestra sensores, motores, pilotos, contador y etapa del proceso mediante indicadores y animaciones. | Cumple |
| R6 | Programar el control en LADDER. | La secuencia principal se implementó mediante contactos, bobinas, `R_TRIG`, `CTU` y `TON`. | Cumple |
| R7 | Simular mediante aproximación controlada por tiempo. | CODESYS usa temporizadores para representar llegada de caja, salida de caja e intervalo entre mandarinas. | Cumple |
| R8 | Implementar un prototipo físico. | Maqueta con dos bandas, Arduino UNO R3, sensores FC-51, puente H L298N, motores de 9 V, pulsadores e indicadores. | Cumple |
| R9 | Utilizar OpenPLC en la implementación física. | OpenPLC ejecuta la lógica LADDER y realiza la lectura/escritura de las I/O del Arduino UNO R3. | Cumple |
| R10 | Controlar el prototipo físico mediante sensores reales. | S1 determina la presencia de caja y S2 genera los eventos de conteo de mandarinas. | Cumple |
| R11 | Validar simulación y prototipo. | Se realizaron pruebas funcionales independientes en CODESYS y en el montaje físico. | Cumple |

## 2.2 Criterios de diseño adoptados

### Separación entre simulación y prototipo

Se utilizaron dos aproximaciones complementarias:

- **CODESYS:** validación funcional controlada por tiempo.
- **OpenPLC:** validación física controlada por sensores.

La HMI de CODESYS representa el proceso de simulación y no se utiliza como enlace de control en tiempo real con el Arduino. Ambas implementaciones verifican la misma secuencia funcional.

### Escalamiento

El proceso real especifica 50 mandarinas por caja. El prototipo utiliza un valor de 5 para completar un ciclo en un tiempo apropiado para laboratorio y demostración.

### Seguridad de operación

La condición `xEmergency` deshabilita `xSystemOn`, lo que conduce a la desenergización lógica de los comandos de movimiento. Adicionalmente, se utiliza un indicador de falla para representar la activación de la emergencia.

> La parada de emergencia implementada corresponde a un prototipo académico de baja tensión y no constituye una función de seguridad certificada para maquinaria industrial.

### Alimentación

Los motores de 9 V se alimentan desde una fuente externa a través del puente H L298N. La lógica del Arduino y la potencia de motores comparten una referencia de tierra común, evitando alimentar los motores directamente desde los GPIO del controlador.

## 2.3 Restricciones identificadas

| Restricción | Impacto en el diseño | Decisión adoptada |
|---|---|---|
| Espacio físico de la maqueta | No es posible representar una línea industrial a escala real. | Se implementó una versión compacta con dos bandas y un embudo de guiado. |
| Tiempo disponible para demostración | Contar 50 objetos por ciclo hace extensa la validación. | Se configuró `PV = 5` en el prototipo. |
| Sensores FC-51 de presencia | No identifican calidad, color o tipo de objeto. | S1 y S2 se asignaron a posiciones y funciones específicas. |
| Motores DC de 9 V | No deben conectarse directamente al Arduino. | Se utilizó un L298N con fuente externa de 9 V. |
| Diferencia entre simulación y planta física | En CODESYS no existen eventos físicos reales. | Se usaron temporizadores para aproximar los sensores durante la simulación. |
| Prototipo de laboratorio | No permite demostrar directamente una producción real de 100 cajas/día. | Se valida la secuencia y repetibilidad del control, no el rendimiento industrial final. |