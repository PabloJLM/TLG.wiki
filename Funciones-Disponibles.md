# Funciones Disponibles

[English](./Available_Functions)

Los VIs del proyecto están organizados en cuatro carpetas. Todos se comunican con la placa por el [protocolo serie](./Comunicación-LabVIEW-ESP32); aquí solo se explica qué hace cada uno.

| Carpeta | Para qué sirve |
|---|---|
| `Basicas` | Abrir y cerrar la conexión, y entradas y salidas básicas |
| `Avanzadas` | Servo, NeoPixel, LCD, generador de funciones e identidad |
| `Interno` | VIs de apoyo que usan los demás |
| `Ejemplos` | Programas completos que usan los VIs anteriores (ver [Ejemplos](./Ejemplos)) |

## Basicas

Todos reciben el recurso VISA y, cuando aplica, el número de canal.

| VI | Qué hace | Comando |
|---|---|---|
| `Open.vi` | Abre el puerto serie a 115200 baudios y deja la placa lista | |
| `Close.vi` | Cierra el puerto. Siempre úsalo al terminar | |
| `Ping.vi` | Comprueba que la placa responde | `F0` |
| `Digital_Write.vi` | Escribe un valor digital en un canal DO | `01` |
| `Digital_Read.vi` | Lee un canal DI y devuelve el estado | `02` |
| `Analog_Read.vi` | Lee un canal AI y devuelve las cuentas del ADC (0 a 4095, o 0 a 1023 en Uno y Nano) | `05` |
| `Analog_Write.vi` | Escribe un valor de 0 a 255 en el DAC (solo placas con DAC) | `06` |
| `PWM_Write.vi` | Escribe un ciclo de trabajo de 0 a 255 a 1 kHz en un canal PWM | `07` |

## Avanzadas

| VI | Qué hace | Comando |
|---|---|---|
| `Servo.vi` | Mueve un servo a un ángulo de 0 a 180 grados | `08` |
| `Neopixel_All.vi` | Pone un color en toda la tira NeoPixel | `03` |
| `Neopixel_Indv.vi` | Pone un color en un solo píxel de la tira | `04` |
| `Neopixel_Pin.vi` | Elige a qué pin está conectada la tira | `0A` |
| `LCD.vi` | Escribe texto en una pantalla LCD I2C de 16x2 | `09` |
| `ID.vi` | Pide la identidad de la placa y su cantidad de canales | `EF` |
| `Gen_start.vi` | Inicia o cambia la onda del generador de funciones (solo ESP32 Wrover) | `D0` |
| `Gen_stop.vi` | Detiene el generador y deja el DAC en 0 | `D1` |
| `Gen_status.vi` | Consulta el estado del generador | `D2` |

## Interno

VIs de apoyo que usan los demás. Los estudiantes no deberían modificarlos, pero sirven para mandar cualquier comando que no tenga VI.

| VI | Qué hace |
|---|---|
| `CMD2.vi` | Envía un comando y lee la respuesta de 2 bytes |
| `CMDLinea.vi` | Envía un comando y lee la respuesta hasta el salto de línea |
| `Shell_exec.vi` | Ejecuta un programa de Windows desde LabVIEW (por ejemplo, abrir el programa de carga) |

## Qué no tiene VI

WiFi, FTP y SD (comandos `C1` a `C6`, solo en el firmware ONLINE) no tienen VI. Se manejan desde el TLG Firmware Installer, el TLG CLI o los bloques de MiLOVIP. Si los necesitas en LabVIEW, usa `CMD2.vi` o `CMDLinea.vi` con los bytes de [Comunicación](./Comunicación-LabVIEW-ESP32#ejemplos-de-trama).

## Cuál VI interno usar para un comando propio

| La respuesta es... | Usa |
|---|---|
| `AA`, `XX`, `A0` o `A1` (2 bytes) | `CMD2.vi` |
| Un número o un texto con salto de línea (analógico, identidad, estado) | `CMDLinea.vi` |

Con el VI equivocado, la respuesta se corta o el VI espera hasta el timeout.

## Convenciones

- Los canales empiezan en 0.
- Una respuesta `XX` indica canal fuera de rango o función no disponible en la placa.
- Termina siempre el programa con el botón **Stop**, no con el botón de abortar, para que `Close.vi` libere el puerto.
