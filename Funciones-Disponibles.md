# Funciones Disponibles

[English](./Available_Functions)

Los VIs del proyecto están organizados en carpetas.

## Basicas

VIs que usan los ejemplos. Todos reciben el recurso VISA y el número de canal.

| VI | Qué hace |
|---|---|
| `Open.vi` | Abre el puerto serie a 115200 baudios y deja la placa lista |
| `Close.vi` | Cierra el puerto (siempre úsalo al terminar) |
| `Digital_Write.vi` | Escribe un valor digital en un canal DO |
| `Digital_Read.vi` | Lee un canal DI y devuelve el estado |
| `Analog_Read.vi` | Lee un canal AI y devuelve un valor de 0 a 4095 |
| `Analog_Write.vi` | Escribe un valor de 0 a 255 en el DAC (solo placas con DAC) |
| `PWM_Write.vi` | Escribe un ciclo de trabajo de 0 a 255 a 1 kHz en un canal PWM |

## Avanzadas

| VI | Qué hace |
|---|---|
| `Neopixel_All.vi` | Pone un color en toda la tira NeoPixel |
| `Neopixel_Sel.vi` | Pone un color en un solo píxel de la tira |

## Interno

VIs de apoyo que usan los demás. Los estudiantes no deberían modificarlos.

| VI | Qué hace |
|---|---|
| `CMD2.vi` | Envía un comando y lee la respuesta de 2 bytes |
| `CMDLinea.vi` | Envía un comando y lee la respuesta hasta el salto de línea |
| `Probador.vi` | Prueba la comunicación con la placa |
| `Shell_exec.vi` | Ejecuta un programa de Windows desde LabVIEW (por ejemplo, abrir el programa de carga) |

## Funciones del firmware

El firmware ofrece más funciones que los VIs básicos. Se usan enviando el comando correspondiente (ver [Comunicación](./Comunicación-LabVIEW-ESP32)) y los ejemplos avanzados las muestran:

| Función | Comando | Ejemplo |
|---|---|---|
| Servo (0 a 180 grados) | `08` | `Servo_Control_Ex.vi` |
| NeoPixel, todos o uno | `03`, `04`, `0A` | `Neopixel_Control_Ex.vi` |
| LCD I2C 16x2 | `09` | `LCD_I2C_Ex.vi` |
| Identidad de la placa | `EF` | `Board_Info_Ex.vi` |
| Generador de funciones en el DAC (solo ESP32 Wrover) | `D0`, `D1`, `D2` | `Function_Generator_Ex.vi` |
| WiFi, FTP y SD (ONLINE) | `C1` a `C6` | sin VI, se manejan desde el Flasher y el Tester |

Con `CMD2.vi` y `CMDLinea.vi` se puede mandar cualquier comando. Hay ejemplos de bytes en [Comunicación](./Comunicación-LabVIEW-ESP32#ejemplos-de-trama).

## Convenciones

- Los canales empiezan en 0.
- Una respuesta `XX` indica canal fuera de rango o función no disponible en la placa.
- Termina siempre el programa con el botón **Stop**, no con el botón de abortar, para que `Close.vi` libere el puerto.
