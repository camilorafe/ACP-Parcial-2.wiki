# 01. Descripción del proceso

## 1.1 Contexto del problema

Fruver 1A S.A. busca automatizar parte de su línea de empaquetamiento de mandarinas de calidad de exportación. En el proceso de referencia, los operarios depositan sobre una primera banda las mandarinas previamente seleccionadas como producto de exportación. Posteriormente, estas son empacadas en cajas de **50 unidades**. Las cajas vacías se desplazan sobre una segunda banda transportadora y, en el proceso manual, su movimiento depende de la intervención de un operario.

La meta empresarial planteada es alcanzar **100 cajas diarias** de producto de exportación.

## 1.2 Propuesta de automatización

La solución desarrollada utiliza dos bandas transportadoras dispuestas para representar el transporte de cajas y mandarinas:

- **Banda de cajas:** posiciona una caja en la estación de llenado y posteriormente retira la caja completa.
- **Banda de mandarinas:** transporta las mandarinas hacia la caja mientras se realiza el conteo.

El proceso es gobernado mediante lógica LADDER. En CODESYS, la dinámica se aproxima mediante temporizadores. En el prototipo físico, las transiciones se producen a partir de sensores reales.

## 1.3 Secuencia automatizada

```text
Sistema detenido
      ↓ START
Búsqueda / transporte de caja
      ↓
S1 detecta caja
      ↓
Banda de cajas detenida
      ↓
Banda de mandarinas activa
      ↓
S2 detecta cada mandarina
      ↓
Conteo
      ↓
Caja llena
      ↓
Banda de mandarinas detenida
      ↓
Banda de cajas activa
      ↓
Retiro de caja
      ↓
Reinicio del conteo
      ↓
Nuevo ciclo
```

## 1.4 Escalamiento del prototipo

La especificación del proceso industrial corresponde a **50 mandarinas por caja**. Sin embargo, para la demostración académica se configuró el contador con un valor de referencia de **5 mandarinas por caja**.

Este escalamiento permite observar en un tiempo razonable todas las etapas del proceso:

- detección de caja;
- activación y parada de ambas bandas;
- conteo unitario;
- condición de caja llena;
- retiro de caja;
- reinicio del ciclo.

El valor de 5 no modifica la lógica de automatización; únicamente reduce el número de eventos requeridos para completar un ciclo durante la validación.

## 1.5 Variables observadas en el proceso

Las principales magnitudes y estados considerados son:

- presencia de caja en S1;
- detección de mandarina en S2;
- estado de la banda de cajas;
- estado de la banda de mandarinas;
- conteo de mandarinas;
- condición de caja llena;
- estado general del sistema;
- Start;
- Stop;
- emergencia;
- indicadores luminosos de funcionamiento y falla.

## 1.6 Alcance y exclusiones

El prototipo se concentra en la automatización del **transporte, posicionamiento y conteo**. La clasificación de la calidad de exportación no se realiza mediante sensores de visión o color.

Los sensores FC-51 utilizados son sensores de presencia. Por esta razón, cada uno se instala en una ubicación específica y cumple una función definida:

- **S1:** presencia de caja.
- **S2:** paso de una mandarina.

El guiado físico de las mandarinas se resuelve mediante la geometría de la maqueta y un embudo mecánico.
