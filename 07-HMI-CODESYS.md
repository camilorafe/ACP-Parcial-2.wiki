# 07. HMI CODESYS

La HMI desarrollada en CODESYS representa visualmente la dinámica del proceso automatizado y permite validar la lógica sin utilizar el prototipo físico.

## 7.1 Funciones de operación

La interfaz incorpora:

- Start.
- Stop.
- Emergency.
- indicador de sistema en funcionamiento;
- indicador de falla/emergencia;
- estado de S1;
- estado de S2;
- estado del motor de cajas;
- estado del motor de mandarinas;
- valor del contador;
- animación de caja;
- animación de mandarina.

## 7.2 Estados mostrados

La interfaz diferencia las principales etapas del proceso:

| Estado visual | Condición |
|---|---|
| Sistema detenido | `NOT xSystemOn` |
| Buscando caja | `xSystemOn AND NOT xS1_BoxPresent` |
| Llenando caja | `xSystemOn AND xS1_BoxPresent AND NOT xBoxFull` |
| Retirando caja | `xSystemOn AND xBoxFull` |

De esta manera, el usuario puede identificar en tiempo real tanto el estado lógico como la etapa física representada.

## 7.3 Simulación basada en tiempo

Los eventos de proceso son aproximados mediante temporizadores:

- llegada de caja: `tBoxArrival`;
- salida de caja: `tBoxExit`;
- intervalo entre mandarinas: `tOrangeInterval`.

Los sensores simulados alimentan la misma lógica de control utilizada para motores, contador y pilotos.

## 7.4 Variables de animación

| Variable | Función en HMI |
|---|---|
| `iBoxAnimX` | Movimiento horizontal de la caja. |
| `iOrangeAnimX` | Movimiento horizontal de la mandarina. |
| `iOrangeAnimY` | Ajuste vertical de la mandarina. |
| `xOrangeVisible` | Muestra u oculta la mandarina. |
| `xAnimPulse` | Pulso de actualización del movimiento. |
| `tAnimClock` | Temporización de la animación. |

La caja se desplaza de acuerdo con el estado del motor correspondiente. La mandarina se anima durante la etapa de llenado y su paso por S2 genera visualmente el evento asociado al conteo.

## 7.5 Relación HMI–prototipo

La HMI valida el proceso en el entorno CODESYS mediante señales simuladas. El prototipo físico se valida de forma independiente en OpenPLC mediante sensores reales. No se requiere una conexión en tiempo real entre CODESYS y el Arduino para demostrar ambos enfoques solicitados.


## 7.6 Captura de la HMI
<img width="822" height="467" alt="image" src="https://github.com/user-attachments/assets/cda3620f-abfa-4fc9-a1b7-dbeb76302e2c" />
</html>