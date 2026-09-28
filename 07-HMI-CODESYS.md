# 07. HMI CODESYS

La HMI representa los elementos principales del proceso y utiliza variables de `PLC_PRG` para controlar las animaciones.

## 7.1 Elementos de la HMI

- Botón de encendido
- Botón de parada
- Botón de emergencia
- Luz de encendido
- Luz de emergencia
- Sensor de naranja
- Sensor de caja
- Motor de naranjas
- Motor de cajas
- Animación de la caja
- Animación de la naranja

## 7.2 Variables de animación

| Variable | Función en HMI |
|---|---|
| `iBoxAnimX` | Movimiento horizontal de la caja |
| `iOrangeAnimX` | Movimiento horizontal de la naranja |
| `iOrangeAnimY` | Ajuste vertical de la naranja |
| `xOrangeVisible` | Mostrar u ocultar la naranja |
| `xAnimPulse` | Actualización del movimiento |
| `tAnimClock` | Temporización de la animación |

## 7.3 Captura de la HMI
<img width="822" height="467" alt="image" src="https://github.com/user-attachments/assets/cda3620f-abfa-4fc9-a1b7-dbeb76302e2c" />
</html>