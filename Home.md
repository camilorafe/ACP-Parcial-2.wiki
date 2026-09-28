<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Automatización de la línea de empaque de mandarinas – Fruver 1A S.A.</h1><p><strong>Curso:</strong> Automatización y Control de Procesos – Internet Industrial de las Cosas<br><strong>Universidad:</strong> Universidad de La Sabana – Facultad de Ingeniería<br><strong>Examen:</strong> Segundo examen parcial<br><strong>Fecha de entrega:</strong> 28 de septiembre de 2026<br><strong>Sustentación:</strong> 29 de septiembre de 2026, 9:00 a. m. — presencial</p><h2>Integrantes</h2><ul><li><p><strong>Simón Montoya Pachón</strong> — Arquitecto de HMI / Programador CODESYS</p></li><li><p><strong>Juan Manuel Calderón</strong> — Diseñador de Hardware / Integrador OpenPLC</p></li><li><p><strong>Camilo Ramírez</strong> — Ingeniero de Validación / Documentación</p></li></ul><h2>Resumen</h2><p>Fruver 1A S.A. busca automatizar su línea de empaquetamiento de mandarinas con calidad de exportación. El proceso plantea el empaquetamiento de <strong>50 mandarinas por caja</strong> y establece como objetivo aumentar la producción hasta <strong>100 cajas diarias</strong>.</p><p>La solución desarrollada se divide en dos niveles:</p><ol><li><p><strong>Simulación en CODESYS:</strong> programación en lenguaje LADDER con una aproximación de proceso controlado por tiempo. Los sensores del proceso son representados mediante condiciones y temporizadores, permitiendo visualizar la dinámica de la línea mediante una interfaz HMI.</p></li><li><p><strong>Prototipo físico:</strong> implementación de la lógica de automatización utilizando una placa <strong>Arduino R4 WiFi</strong>, sensores, actuadores, indicadores luminosos y elementos de mando. En esta etapa se busca representar el control mediante sensores reales.</p></li></ol><p>La simulación implementa el arranque mediante Start, el enclavamiento del sistema, la parada mediante Stop o emergencia, el desplazamiento de las cajas, el conteo de objetos/mandarinas y la salida de la caja llena.</p><p>En el prototipo físico se verificó el funcionamiento de Start, Stop y la parada de emergencia. También se verificó una condición de límite en la cual el sistema se detiene después de detectar cinco objetos. Durante las pruebas se identificó una limitación del sistema de detección: actualmente el sensor detecta presencia de objetos, pero no permite diferenciar entre una mandarina y una caja.</p><h2>Funcionamiento general</h2><ol><li><p>El operador activa <strong>Start</strong>.</p></li><li><p>El sistema queda habilitado para ejecutar el ciclo automático.</p></li><li><p>La banda de cajas transporta la caja hasta la zona de llenado.</p></li><li><p>La presencia de la caja se utiliza como condición para continuar con el proceso.</p></li><li><p>Las mandarinas son detectadas y contabilizadas.</p></li><li><p>Al alcanzar la condición de caja llena, se detiene la alimentación de mandarinas.</p></li><li><p>La banda de cajas retira la caja llena.</p></li><li><p>El ciclo puede repetirse.</p></li><li><p><strong>Stop</strong> detiene el proceso.</p></li><li><p>La <strong>emergencia</strong> detiene el proceso.</p></li></ol><h2>Parámetros actuales de simulación</h2>
Parámetro | Valor
-- | --
Tiempo de llegada de caja | 8 s
Tiempo de salida de caja llena | 4 s
Intervalo de simulación entre mandarinas | 7,8 s
Conteo utilizado actualmente en simulación | 5
Requerimiento real del proceso | 50 mandarinas/caja
Ciclo de MainTask | 20 ms
Ciclo de visualización | 100 ms

<blockquote><p><strong>Importante:</strong> el valor de 5 corresponde a la configuración actual de simulación/prototipo. El requerimiento planteado en el enunciado es de 50 mandarinas por caja y no debe confundirse con el valor experimental de 5.</p></blockquote><h2>Índice</h2><ol><li><p><a href="https://chatgpt.com/c/Descripcion-del-problema">Descripción del problema</a></p></li><li><p><a href="https://chatgpt.com/c/Requisitos-y-restricciones">Requisitos y restricciones de diseño</a></p></li><li><p><a href="https://chatgpt.com/c/Estandares-de-ingenieria">Estándares de ingeniería aplicados</a></p></li><li><p><a href="https://chatgpt.com/c/Diseno-de-la-solucion">Diseño de la solución</a></p></li><li><p><a href="https://chatgpt.com/c/Definicion-de-variables">Definición de variables</a></p></li><li><p><a href="https://chatgpt.com/c/Circuito-electrico">Circuito eléctrico</a></p></li><li><p><a href="https://chatgpt.com/c/Programacion-LADDER-CODESYS">Programación LADDER en CODESYS</a></p></li><li><p><a href="https://chatgpt.com/c/HMI-CODESYS">HMI en CODESYS</a></p></li><li><p><a href="https://chatgpt.com/c/Prototipo-OpenPLC">Prototipo con OpenPLC</a></p></li><li><p><a href="https://chatgpt.com/c/Validacion">Validación</a></p></li><li><p><a href="https://chatgpt.com/c/Roles-y-contribuciones">Roles y contribuciones</a></p></li><li><p><a href="https://chatgpt.com/c/Uso-de-IA">Uso de Inteligencia Artificial</a></p></li><li><p><a href="https://chatgpt.com/c/Aprendizajes-y-mejoras">Aprendizajes y mejoras futuras</a></p></li><li><p><a href="https://chatgpt.com/c/Referencias-y-anexos">Referencias y anexos</a></p></li></ol><h2>Estado de información pendiente</h2><p>Los siguientes elementos serán completados posteriormente:</p><ul><li><p>Diagrama eléctrico definitivo.</p></li><li><p>Tabla de direccionamiento físico de entradas y salidas.</p></li><li><p>Evidencia/capturas completas de la HMI.</p></li><li><p>Evidencia adicional de pruebas del prototipo.</p></li><li><p>Descripción de errores y ajustes realizados durante el montaje.</p></li><li><p>Acta de reunión/evaluación del equipo.</p></li><li><p>Enlace al repositorio.</p></li><li><p>Enlace al video de validación.</p></li><li><p>Referencias bibliográficas definitivas en formato IEEE.</p></li></ul></body></html><!--EndFragment-->
</body>
</html># Automatización de la línea de empaque de mandarinas – Fruver 1A S.A.

**Curso:** Automatización y Control de Procesos – Internet Industrial de las Cosas
**Universidad:** Universidad de La Sabana – Facultad de Ingeniería
**Examen:** Segundo examen parcial
**Fecha de entrega:** 28 de septiembre de 2026
**Sustentación:** 29 de septiembre de 2026, 9:00 a. m. — presencial

## Integrantes

* **Simón Montoya Pachón** — Arquitecto de HMI / Programador CODESYS
* **Juan Manuel Calderón** — Diseñador de Hardware / Integrador OpenPLC
* **Camilo Ramírez** — Ingeniero de Validación / Documentación

## Resumen

Fruver 1A S.A. busca automatizar su línea de empaquetamiento de mandarinas con calidad de exportación. El proceso plantea el empaquetamiento de **50 mandarinas por caja** y establece como objetivo aumentar la producción hasta **100 cajas diarias**.

La solución desarrollada se divide en dos niveles:

1. **Simulación en CODESYS:** programación en lenguaje LADDER con una aproximación de proceso controlado por tiempo. Los sensores del proceso son representados mediante condiciones y temporizadores, permitiendo visualizar la dinámica de la línea mediante una interfaz HMI.
2. **Prototipo físico:** implementación de la lógica de automatización utilizando una placa **Arduino R4 WiFi**, sensores, actuadores, indicadores luminosos y elementos de mando. En esta etapa se busca representar el control mediante sensores reales.

La simulación implementa el arranque mediante Start, el enclavamiento del sistema, la parada mediante Stop o emergencia, el desplazamiento de las cajas, el conteo de objetos/mandarinas y la salida de la caja llena.

En el prototipo físico se verificó el funcionamiento de Start, Stop y la parada de emergencia. También se verificó una condición de límite en la cual el sistema se detiene después de detectar cinco objetos. Durante las pruebas se identificó una limitación del sistema de detección: actualmente el sensor detecta presencia de objetos, pero no permite diferenciar entre una mandarina y una caja.

## Funcionamiento general

1. El operador activa **Start**.
2. El sistema queda habilitado para ejecutar el ciclo automático.
3. La banda de cajas transporta la caja hasta la zona de llenado.
4. La presencia de la caja se utiliza como condición para continuar con el proceso.
5. Las mandarinas son detectadas y contabilizadas.
6. Al alcanzar la condición de caja llena, se detiene la alimentación de mandarinas.
7. La banda de cajas retira la caja llena.
8. El ciclo puede repetirse.
9. **Stop** detiene el proceso.
10. La **emergencia** detiene el proceso.

## Parámetros actuales de simulación

| Parámetro                                  |              Valor |
| ------------------------------------------ | -----------------: |
| Tiempo de llegada de caja                  |                8 s |
| Tiempo de salida de caja llena             |                4 s |
| Intervalo de simulación entre mandarinas   |              7,8 s |
| Conteo utilizado actualmente en simulación |                  5 |
| Requerimiento real del proceso             | 50 mandarinas/caja |
| Ciclo de `MainTask`                        |              20 ms |
| Ciclo de visualización                     |             100 ms |

> **Importante:** el valor de 5 corresponde a la configuración actual de simulación/prototipo. El requerimiento planteado en el enunciado es de 50 mandarinas por caja y no debe confundirse con el valor experimental de 5.

## Índice

1. [[Descripción del problema](https://chatgpt.com/c/Descripcion-del-problema)](Descripcion-del-problema)
2. [[Requisitos y restricciones de diseño](https://chatgpt.com/c/Requisitos-y-restricciones)](Requisitos-y-restricciones)
3. [[Estándares de ingeniería aplicados](https://chatgpt.com/c/Estandares-de-ingenieria)](Estandares-de-ingenieria)
4. [[Diseño de la solución](https://chatgpt.com/c/Diseno-de-la-solucion)](Diseno-de-la-solucion)
5. [[Definición de variables](https://chatgpt.com/c/Definicion-de-variables)](Definicion-de-variables)
6. [[Circuito eléctrico](https://chatgpt.com/c/Circuito-electrico)](Circuito-electrico)
7. [[Programación LADDER en CODESYS](https://chatgpt.com/c/Programacion-LADDER-CODESYS)](Programacion-LADDER-CODESYS)
8. [[HMI en CODESYS](https://chatgpt.com/c/HMI-CODESYS)](HMI-CODESYS)
9. [[Prototipo con OpenPLC](https://chatgpt.com/c/Prototipo-OpenPLC)](Prototipo-OpenPLC)
10. [[Validación](https://chatgpt.com/c/Validacion)](Validacion)
11. [[Roles y contribuciones](https://chatgpt.com/c/Roles-y-contribuciones)](Roles-y-contribuciones)
12. [[Uso de Inteligencia Artificial](https://chatgpt.com/c/Uso-de-IA)](Uso-de-IA)
13. [[Aprendizajes y mejoras futuras](https://chatgpt.com/c/Aprendizajes-y-mejoras)](Aprendizajes-y-mejoras)
14. [[Referencias y anexos](https://chatgpt.com/c/Referencias-y-anexos)](Referencias-y-anexos)

## Estado de información pendiente

Los siguientes elementos serán completados posteriormente:

* Diagrama eléctrico definitivo.
* Tabla de direccionamiento físico de entradas y salidas.
* Evidencia/capturas completas de la HMI.
* Evidencia adicional de pruebas del prototipo.
* Descripción de errores y ajustes realizados durante el montaje.
* Acta de reunión/evaluación del equipo.
* Enlace al repositorio.
* Enlace al video de validación.
* Referencias bibliográficas definitivas en formato IEEE.