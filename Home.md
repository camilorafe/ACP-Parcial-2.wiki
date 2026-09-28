# Automatización de la Línea de Empacado de Mandarinas – Fruver 1A S.A.

**Curso:** Automatización y Control de Procesos – Internet Industrial de las Cosas  
**Universidad:** Universidad de La Sabana – Facultad de Ingeniería  
**Evaluación:** Segundo Examen Parcial  
**Fechas:** Entrega de documentación: 28 de septiembre de 2026 | Sustentación presencial: 29 de septiembre de 2026 (9:00 a. m.)[cite: 2]  

---

## Equipo de Ingeniería y Autores

* **Camilo Ramírez Fernández**  
* **Simón Montoya Pachón**  
* **Juan Manuel Calderón Quintero**  

---

## Resumen Ejecutivo

La empresa Fruver 1A S.A. proyecta consolidar su posicionamiento en el mercado internacional de exportación de mandarinas mediante la automatización de su línea de empaquetamiento, con una meta operativa de 100 cajas diarias de calidad de exportación, estipulando 50 unidades por contenedor[cite: 2]. 

La solución de ingeniería implementada integra un sistema de control basado en PLC, instrumentación de campo y actuadores electromecánicos, estructurado en dos fases complementarias:
1. **Simulación Dinámica en CODESYS:** Entorno HMI animado con programación en lenguaje LADDER bajo un enfoque de control por tiempo, utilizando bloques temporizadores (`TON`) para la emulación de señales de sensor[cite: 1, 2].
2. **Prototipado Físico en OpenPLC:** Plataforma de ejecución de lógica LADDER orientada a eventos y control por sensores reales para el manejo de actuadores de campo[cite: 2].

---

## Funcionamiento Funcional del Sistema (Simulación)

* **Arranque y Enclavamiento:** El operador activa el sistema mediante el pulsador de marcha (`Start`), estableciendo un enclavamiento lógico que se mantiene activo hasta la recepción de una orden de paro (`Stop`) o la activación de la parada de emergencia, encendiendo simultáneamente el indicador luminoso de marcha (`xPilotRun`)[cite: 1, 2].
* **Gestión de Contenedores:** La banda transportadora de cajas posiciona un contenedor vacío bajo la estación de llenado mediante la detección del sensor de presencia (`S1`)[cite: 1].
* **Dosificación y Conteo de Fruta:** Con el contenedor posicionado, se habilita la banda transportadora de producto. El sensor óptico (`S2`) registra el paso de cada unidad, incrementando el registro de un contador ascendente (`CTU`)[cite: 1].
* **Evacuación de Lote:** Al completarse la capacidad nominal de la caja, se detiene la alimentación de fruta y se acciona la evacuación de la caja llena. El ciclo se reinicia de manera continua con la llegada del siguiente contenedor[cite: 1].
* **Gestión de Anomalías:** El accionamiento de la parada de emergencia desenergiza el sistema y conmuta el indicador luminoso de fallo (`xPilotFault`)[cite: 1, 2].

---

## Parámetros Operativos de la Simulación

| Parámetro del Proceso | Valor Configurado | Variable Asociada |
| :--- | :--- | :--- |
| Retardo de llegada de caja vacía | 8 segundos | `tBoxArrival`[cite: 1, 2] |
| Retardo de salida de caja llena | 4 segundos | `tBoxExit`[cite: 1, 2] |
| Intervalo entre unidades de fruta | 7.8 segundos | `tOrangeInterval`[cite: 1] |
| Unidades por caja (Valor Preestablecido) | 5 (Escala de pruebas / 50 nominal) | `fbOrangeCounter`[cite: 1] |
| Ciclo de ejecución del PLC | 20 milisegundos | `MainTask`[cite: 1] |

---

## Índice de Contenidos de la Wiki

1. [Descripción del Problema](Problem-Description.md)
2. [Requisitos y Restricciones de Diseño](Design-Requirements.md)
3. [Estándares de Ingeniería Aplicados](Engineering-Standards.md)
4. [Diseño de la Solución (Diagramas Secuenciales)](Process-Workflow.md)
5. [Definición de Variables (CODESYS y OpenPLC)](Variable-Mapping.md)
6. [Diagrama de Circuito Eléctrico](Electrical-Schematics.md)
7. [Programación LADDER en CODESYS](Ladder-Programming.md)
8. [Interfaz HMI en CODESYS](HMI-Design.md)
9. [Implementación en Prototipo OpenPLC](OpenPLC-Implementation.md)
10. [Validación y Pruebas](Validation.md)
11. [Roles, Contribuciones y Actas de Reunión](Team-Roles.md)
12. [Declaración del Uso de Inteligencia Artificial](AI-Usage.md)
13. [Aprendizajes y Mejoras Futuras](Future-Improvements.md)
14. [Referencias y Anexos (Formato IEEE)](References.md)