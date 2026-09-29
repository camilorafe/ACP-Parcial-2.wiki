# 09. Validación

La validación se realizó en dos niveles: simulación en CODESYS y prototipo físico controlado por OpenPLC.

## 9.1 Criterios de aceptación

Se consideró satisfactoria la solución si era capaz de:

1. iniciar y detener el sistema;
2. reaccionar ante una emergencia;
3. transportar una caja hasta la estación de llenado;
4. detectar la presencia de la caja;
5. activar la banda de mandarinas únicamente cuando existe una caja;
6. contar una vez por cada detección de S2;
7. reconocer la condición de caja llena;
8. retirar la caja llena;
9. reiniciar el conteo y repetir automáticamente el ciclo;
10. indicar los estados principales mediante HMI y pilotos.

## 9.2 Validación de la simulación CODESYS

| Prueba | Comportamiento esperado | Resultado |
|---|---|---|
| Start | `xSystemOn` se habilita y comienza la secuencia. | Cumple |
| Búsqueda de caja | La banda de cajas permanece activa hasta la llegada simulada a S1. | Cumple |
| Detección de caja | La banda de cajas se detiene y comienza el llenado. | Cumple |
| Pulsos de S2 | Se genera un evento de conteo por cada mandarina simulada. | Cumple |
| Conteo | El valor aumenta progresivamente hasta 5. | Cumple |
| Caja llena | Se detiene la banda de mandarinas y se habilita la salida de caja. | Cumple |
| Salida de caja | S1 vuelve a FALSE y el contador se reinicia. | Cumple |
| Stop | Se deshabilita el sistema. | Cumple |
| Emergency | Se deshabilita el proceso y se representa la condición de falla. | Cumple |
| HMI | Muestra estados de proceso, sensores, actuadores y animaciones. | Cumple |

## 9.3 Validación del prototipo físico

| Prueba | Método | Resultado |
|---|---|---|
| Pulsador Start | Activación manual de la entrada D2. | Cumple |
| Pulsador Stop | Activación manual de D3 durante el ciclo. | Cumple |
| Emergency | Activación de D4 con motores en operación. | Cumple |
| Sensor S1 | Introducción y retiro de una caja en la zona de detección. | Cumple |
| Sensor S2 | Paso individual de objetos frente al sensor. | Cumple |
| Conteo a 5 | Cinco detecciones sucesivas de S2. | Cumple |
| Motor de cajas | Verificación de arranque/parada según S1 y `xBoxFull`. | Cumple |
| Motor de mandarinas | Verificación de operación únicamente durante el llenado. | Cumple |
| Nuevo ciclo | Retiro de caja llena y posicionamiento de una nueva caja. | Cumple |
| Pilotos | Verificación de funcionamiento y condición de emergencia. | Cumple |

## 9.4 Ajustes realizados durante la integración

Durante el desarrollo se realizaron ajustes iterativos antes de alcanzar el funcionamiento final:

- calibración de los tiempos y desplazamientos utilizados por la animación de CODESYS;
- ajuste de las posiciones iniciales y finales de caja y mandarina en la HMI;
- ajuste de sensibilidad de los FC-51 para la geometría real de la maqueta;
- utilización de `R_TRIG` para impedir múltiples conteos durante una misma detección;
- separación entre alimentación de control y alimentación de motores;
- implementación de GND común entre Arduino, L298N y fuente;
- revisión del control del L298N para que los motores respondan a D7 y D8 y no permanezcan habilitados independientemente del estado del PLC;
- escalamiento del contador a cinco unidades para hacer observable un ciclo completo durante la demostración.

Estos ajustes forman parte del proceso de refinamiento del diseño y permitieron pasar de una validación por simulación a una validación física.

## 9.5 Resultado general

La solución permite completar de forma repetitiva el ciclo de posicionamiento de caja, llenado, conteo, retiro y reinicio. La simulación y el prototipo utilizan el mismo criterio funcional, pero cada uno representa el entorno de manera distinta:

- CODESYS: eventos generados por tiempo.
- OpenPLC: eventos generados por sensores físicos.

El prototipo demuestra la funcionalidad del control. La meta industrial de 100 cajas por día no se valida directamente debido al escalamiento del montaje; su evaluación requeriría definir velocidades, tiempos de ciclo, disponibilidad y capacidad de la línea a escala industrial.

## 9.6 Evidencias

### HMI CODESYS

<img width="822" height="467" alt="HMI CODESYS" src="https://github.com/user-attachments/assets/cda3620f-abfa-4fc9-a1b7-dbeb76302e2c" />

### Prototipo físico

<img width="1600" height="900" alt="Prototipo físico" src="https://github.com/user-attachments/assets/80507e75-82be-4463-ad9e-ac7372ad7649" />

### Video de validación

https://youtu.be/OD_rIwZU2TE