# Automatización de línea de empaque de mandarinas

*Fruver 1A S.A. — Automatización y Control de Procesos / Internet Industrial de las Cosas*

## Integrantes y contribuciones

| Integrante | Rol principal | Contribuciones |
|---|---|---|
| Simón Montoya Pachón | Programación CODESYS y HMI | Desarrollo y ajuste de la lógica de simulación, temporizadores, animaciones de caja y mandarina, visualización de estados y pruebas de la HMI. |
| Juan Manuel Calderón | Hardware e integración OpenPLC | Integración del Arduino UNO R3, sensores FC-51, puente H L298N, motores, pulsadores, indicadores y pruebas del prototipo físico. |
| Camilo Ramírez | Validación y documentación | Organización de pruebas, registro de resultados, documentación técnica y consolidación de evidencias. |

> Aunque se asignaron roles principales, los tres integrantes participaron en el diseño, construcción, ensamble, pruebas y ajustes finales de la maqueta.

## Objetivo

Diseñar, implementar y validar una solución de automatización para la línea de empaque de mandarinas de calidad de exportación de Fruver 1A S.A., utilizando programación LADDER, sensores, actuadores e indicadores.

La solución se valida en dos niveles:

- **Simulación en CODESYS:** proceso controlado por tiempo, con HMI animada y visualización de sensores, actuadores y estados.
- **Prototipo físico en OpenPLC:** proceso controlado por sensores reales sobre un Arduino UNO R3, con dos bandas transportadoras, sensores FC-51, motores DC y señalización.

El proceso industrial de referencia contempla **50 mandarinas por caja** y una meta de **100 cajas diarias**. Para el prototipo académico se utilizó una escala de **5 mandarinas por caja**, con el fin de demostrar completamente la secuencia de control en un montaje de laboratorio.

## Alcance de la solución

La automatización implementada realiza la siguiente secuencia:

1. Inicio mediante pulsador o HMI.
2. Transporte de una caja hacia la zona de llenado.
3. Detección de la caja mediante el sensor S1.
4. Detención de la banda de cajas y activación de la banda de mandarinas.
5. Detección individual de mandarinas mediante S2.
6. Conteo hasta alcanzar el límite configurado.
7. Detención de la banda de mandarinas.
8. Activación de la banda de cajas para retirar la caja llena.
9. Reinicio del contador y repetición automática del ciclo.
10. Parada normal y parada de emergencia mediante controles físicos y HMI.

La selección de calidad de la fruta no se automatiza mediante visión artificial. En el prototipo, la alimentación y guiado se representan mecánicamente mediante la estructura y el embudo de la maqueta.

## Navegación

- [Descripción del proceso](01-Descripcion-del-proceso)
- [Requerimientos y criterios de diseño](02-Requerimientos)
- [Arquitectura de la solución](03-Arquitectura-de-la-solucion)
- [Definición de variables](04-Definicion-de-variables)
- [Diagrama secuencial](05-Diagrama-secuencial)
- [Programación LADDER](06-Programacion-LADDER)
- [HMI CODESYS](07-HMI-CODESYS)
- [Prototipo físico](08-Prototipo-fisico)
- [Validación](09-Validacion)
- [Uso de IA](10-Uso-de-IA)
- [Referencias y anexos](11-Referencias-y-anexos)
