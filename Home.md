# Automatización de la Línea de Empaquetamiento de Mandarinas (Fruver 1A S.A.)

Documentación técnica oficial del proyecto de automatización para el Segundo Examen Parcial de Automatización y Control de Procesos e Internet Industrial de las Cosas (Universidad de La Sabana, 2026-2)[cite: 2].

---

## 1. Información del Equipo y Roles

* **Integrante 1:** Simón Montoya Pachón – **Rol:** [Ej: Arquitecto de Software / Programador CODESYS] – **Contribuciones:** [Descripción detallada de aportes en el diseño, desarrollo de lógica LADDER y HMI].
* **Integrante 2:** Juan Manuel Calderón – **Rol:** [Ej: Ingeniero de Hardware / Integrador OpenPLC] – **Contribuciones:** [Descripción detallada de aportes en el montaje, conexionado y validación del prototipo físico].
* **Integrante 3:** Camilo Ramírez – **Rol:** [Ej: Ingeniero de Validación / Documentación] – **Contribuciones:** [Descripción detallada de aportes en pruebas de simulación, integración y redacción de la Wiki].

---

## 2. Descripción del Proyecto y Restricciones de Diseño

La empresa Fruver 1A S.A. requiere la automatización de su línea de empaquetamiento de mandarinas de exportación con el objetivo de alcanzar una producción de 100 cajas diarias, conteniendo cada caja 50 unidades[cite: 2].

### Estándares de Diseño de Ingeniería y Restricciones:
* **Diseño Ingenieril (60% de la evaluación):** Refinamiento de la solución al problema planteado mediante conceptos teóricos y prácticos vistos en clase, validando el funcionamiento tanto a nivel de simulación como en prototipado físico[cite: 2].
* **Seguridad (Safety):** Implementación de paradas de emergencia físicas y lógicas para el desacoplamiento seguro del sistema, activando indicadores luminosos de fallo (`xPilotFault`)[cite: 2].
* **Control por Tiempo (Simulación HMI):** Estructuración en CODESYS empleando bloques temporizadores (`TON`) para simular la dinámica de llegada de cajas ($8\text{s}$), salida de cajas ($4\text{s}$) y el intervalo entre mandarinas ($7.8\text{s}$)[cite: 1, 2].
* **Control por Sensores (Prototipo Físico):** Integración con plataformas OpenPLC para la lectura de sensores reales y el control directo de actuadores (motores y bandas transportadoras)[cite: 2].
* **Normativa:** Programación desarrollada bajo el estándar internacional IEC 61131-3 en lenguaje LADDER[cite: 2].

---

## 3. Tabla de Definición de Variables

A partir del código fuente en CODESYS, se definen las variables del sistema clasificadas según su atributo, tipo y descripción:

| Nombre de Variable | Atributo / Tipo | Descripción |
| :--- | :--- | :--- |
| `xStart` | Entrada (BOOL) | Pulsador de arranque del operador[cite: 1]. |
| `xStop` | Entrada (BOOL) | Pulsador de parada normal del proceso[cite: 1]. |
| `xEmergency` | Entrada (BOOL) | Pulsador de parada de emergencia[cite: 1]. |
| `xS1_BoxPresent` | Sensor / Interno (BOOL) | Detector de presencia de caja en la estación de llenado[cite: 1]. |
| `xS2_OrangeSensor` | Sensor / Interno (BOOL) | Sensor de conteo de mandarinas[cite: 1]. |
| `xSystemOn` | Memoria / Relay (BOOL) | Bandera interna de estado de sistema activo[cite: 1]. |
| `xBoxFull` | Memoria / Relay (BOOL) | Indicador de caja que alcanzó el límite de capacidad[cite: 1]. |
| `xMotorBoxes` | Salida (BOOL) | Actuador de la banda transportadora de cajas[cite: 1]. |
| `xMotorOranges` | Salida (BOOL) | Actuador de la banda transportadora de mandarinas[cite: 1]. |
| `xPilotRun` | Salida (BOOL) | Luz piloto de funcionamiento normal[cite: 1]. |
| `xPilotFault` | Salida (BOOL) | Luz piloto indicadora de fallo o emergencia[cite: 1]. |
| `fbOrangeCounter` | Bloque (CTU) | Contador de mandarinas por caja (PV = 5 en simulación / 50 real)[cite: 1]. |
| `tBoxArrival` | Bloque (TON) | Temporizador de retardo para llegada de cajas ($8\text{s}$)[cite: 1, 2]. |
| `tBoxExit` | Bloque (TON) | Temporizador de retardo para salida de cajas ($4\text{s}$)[cite: 1, 2]. |

---

## 4. Diagrama de Circuito Eléctrico y Conexión al PLC

*Nota: Insertar el diagrama esquemático de conexiones eléctricas (Fritzing, AutoCAD o PDF) que detalle la interfaz entre los sensores físicos (inductivos y ópticos), los actuadores (motores de corriente continua o AC mediante relés), las luces piloto, el pulsador de parada de emergencia y los pines de E/S del hardware del PLC.*

---

## 5. Diagrama de Actividades / Secuencial del Proceso

1. **Inicialización:** El operador acciona `xStart`, validando previamente la ausencia de fallas en `xEmergency` y `xStop`. Se activa la bandera `xSystemOn` y el indicador luminoso `xPilotRun`[cite: 1, 2].
2. **Transporte de Caja:** La banda transportadora de cajas se acciona (`xMotorBoxes`) hasta que el sensor `xS1_BoxPresent` detecta la posición correcta de la caja[cite: 1].
3. **Proceso de Llenado:** Se activa la banda transportadora de mandarinas (`xMotorOranges`). Cada objeto detectado por el sensor `xS2_OrangeSensor` genera un flanco de subida (`R_TRIG`), incrementando el contador (`fbOrangeCounter`)[cite: 1].
4. **Finalización de Ciclo:** Al completarse el valor preestablecido (`PV`), se activa `xBoxFull`, deteniendo la alimentación de mandarinas e iniciando el temporizador de salida de caja llena (`tBoxExit`) para restablecer el ciclo[cite: 1].

---

## 6. Programación LADDER (Implementación CODESYS)

La lógica de control desarrollada en CODESYS V3.5 se encuentra contenida en el archivo XML del repositorio (`Parcial Final .xml`). La arquitectura se divide en las siguientes redes principales:

* **Control de Estado (Redes 1 a 3):** Implementación de lógica de enclavamiento (Set/Reset) para la variable `xSystemOn`, condicionada por las entradas de marcha, parada y emergencia[cite: 1].
* **Detección de Flancos (Red 4):** Uso del bloque funcional `R_TRIG` (`fbS2Edge`) para asegurar el conteo preciso de los pulsos del sensor óptico de mandarinas[cite: 1].
* **Conteo (Red 5):** Bloque contador ascendente `CTU` (`fbOrangeCounter`) configurado con variable de valor preestablecido (`PV`)[cite: 1].
* **Animaciones HMI (Redes 11 a 13):** Uso de bloques operadores aritméticos (`ADD`, `SUB`, `MOVE`) sincronizados con un reloj de pulso (`tAnimClock`) para representar gráficamente el desplazamiento horizontal de la caja (`iBoxAnimX`) y la caída de la fruta (`iOrangeAnimX`)[cite: 1].

---

## 7. Declaración del Uso de Herramientas de Inteligencia Artificial

De conformidad con los lineamientos institucionales y los requerimientos de la rúbrica:

1. **Herramientas Consultadas:** Google Gemini[cite: 2].
2. **Instrucciones / Prompts Empleados:** 
   * *Prompt:* "Ayúdame a estructurar la interpretación del archivo XML de CODESYS para la extracción de variables del bloque PLC_PRG."
   * *Prompt:* "Genera la documentación técnica en formato Markdown para una Wiki de ingeniería industrial enfocada en control secuencial con temporizadores y contadores en Ladder."
3. **Validación de Resultados:** El equipo de trabajo verificó la exactitud técnica de cada variable y bloque lógico contrastándolos directamente con el entorno de desarrollo CODESYS V3.5, garantizando la consistencia y veracidad de la solución implementada.

---

## 8. Enlace al Video Demostrativo y Archivos del Proyecto

* **Enlace al Video de Sustentación:** [Insertar enlace de MS Teams con permisos de reproducción directa sin descarga previa][cite: 2].
* **Archivos Adjuntos:** Los códigos fuente en formato comprimido (`.zip`) correspondientes a CODESYS y OpenPLC se encuentran alojados en la sección de entregables del repositorio.