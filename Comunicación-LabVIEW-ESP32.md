# Comunicación LabVIEW y placa

[English](./LabVIEW-ESP32-Communication)

LabVIEW habla con la placa por **VISA serie** a **115200 baudios, 8 bits de datos, sin paridad, 1 bit de parada**. Cada comando es una secuencia de bytes; la placa responde con 2 bytes en casi todos los casos.

## Esquema general

```
LabVIEW (VISA)   --  comando (1 byte + parámetros)  -->   placa
LabVIEW (VISA)   <--  respuesta                       --   placa
```

Todos los VIs hacen lo mismo: **Flush, Write, Read**.

## Respuestas

| Respuesta | Significado |
|---|---|
| `AA` | Escritura correcta |
| `A0` o `A1` | Lectura digital (nivel bajo o alto) |
| `XX` | Error: canal fuera de rango, o la placa no tiene esa función |
| Texto terminado en salto de línea | Lectura analógica, identidad y estado ONLINE (se leen hasta el `\n`) |

## Canales

LabVIEW manda el **número de canal**, no el pin. El firmware traduce el canal al pin según la placa. Las tablas están en [Hardware compatible](./Hardware_compatible) y en `firmware\PINOUT.md`.

## Comandos

Los bytes se muestran en hexadecimal.

| Comando | Función | Bytes enviados | Respuesta |
|---|---|---|---|
| `01` | Salida digital (DO) | `01 canal valor` | `AA` o `XX` |
| `02` | Entrada digital (DI) | `02 canal 00` | `A0`, `A1` o `XX` |
| `03` | NeoPixel, todos | `03 R G B` | `AA` |
| `04` | NeoPixel, uno | `04 índice R G B` | `AA` o `XX` |
| `05` | Entrada analógica (AI) | `05 canal` | Texto `0` a `4095` (`0` a `1023` en Uno y Nano) y salto de línea |
| `06` | Salida analógica (DAC) | `06 canal valor` | `AA` o `XX` (valor de 0 a 255) |
| `07` | PWM | `07 canal ciclo` | `AA` o `XX` (ciclo de 0 a 255, 1 kHz) |
| `08` | Servo | `08 canal ángulo` | `AA` o `XX` (ángulo de 0 a 180) |
| `09` | LCD I2C | `09 dirección columna fila largo texto...` | `AA` |
| `0A` | Elegir el pin de la tira NeoPixel | `0A opción` | `AA` o `XX` |
| `EF` | Identidad | `EF` | Línea de texto |
| `F0` | Ping | `F0` | `AA` |

### Entrada analógica

La respuesta es un número en texto seguido de salto de línea (por ejemplo `2048`). Valores especiales:

- `-1`: lectura no disponible en este momento (pines ADC2 con WiFi conectado).
- `-2`: canal inválido.

El valor son las cuentas del ADC en su resolución nativa, sin escalar: 0 a 4095 en ESP32, Nano ESP32 y Nucleo (12 bits) y 0 a 1023 en Uno y Nano (10 bits).

### LCD I2C

`09 dirección columna fila largo texto`. La pantalla es de 16x2: la columna llega hasta 15, la fila hasta 1 y el texto hasta 16 caracteres (valores mayores se recortan). La dirección I2C suele ser 0x27 o 0x3F.

### NeoPixel

- `03` pone el mismo color a todos los pixeles de la tira (hasta 16).
- `04` cambia solo el pixel indicado por el índice.
- `0A` elige a qué pin está conectada la tira: la opción 0 es el pin por defecto de la placa y las siguientes son los pines alternativos de la tabla NeoPixel.

### Identidad

`EF` devuelve una línea con este formato:

```
LV,variante,versión,mac,placa,nDI,nDO,nAI,nAO,nPWM,nSERVO,nNEO
```

El campo `mac` solo tiene valor en las variantes ONLINE; en las demás es `-`. Los números finales son la cantidad de canales de cada tipo. Esto permite que un VI se adapte a la placa conectada.

## Comandos de la variante ONLINE

Solo existen en los firmwares ONLINE (ESP32 y Nano ESP32). Las credenciales se guardan en la memoria flash de la placa.

| Comando | Función | Bytes enviados | Respuesta |
|---|---|---|---|
| `C1` | Guardar WiFi | `C1 largoSSID largoClave SSID clave` | `AA` o `XX` |
| `C2` | Conectar al WiFi (no bloquea) | `C2` | `AA` o `XX` |
| `C3` | Estado | `C3` | `wifi,ip,rssi,ftp,sdMB` y salto de línea |
| `C4` | Desconectar | `C4` | `AA` |
| `C5` | Guardar usuario y clave del FTP | `C5 largoUsuario largoClave usuario clave` | `AA` o `XX` |
| `C6` | Encender o apagar el FTP | `C6 on` | `AA` o `XX` |

Estado del WiFi: 0 apagado, 1 conectando, 2 conectado, 3 fallo. Estado del FTP: 0 apagado, 1 activo, 2 error de SD. Después de `C2` conviene consultar `C3` hasta que el WiFi indique 2. El radio arranca apagado, así que el ADC2 funciona hasta que se conecte.

El FTP expone la tarjeta SD: el cliente es la computadora (Explorador de Windows, FileZilla, etc.).

**Limitación conocida de la versión ONLINE (firmware 3.0.0).** Si se manda `C4` sin haber conectado el WiFi, la placa envía primero una línea de error del sistema (`... ESP_ERR_WIFI_NOT_INIT`) y después el `AA`. Quien lea solo 2 bytes recibe `[ ` y queda desincronizado. Manda `C4` solo cuando `C3` indique que el WiFi está conectando o conectado (estado 1 o 2), o vacía el buffer después de mandarlo.

## Comandos del generador de funciones del DAC

Hacen que la placa genere la onda sola, así que la frecuencia ya no depende de la velocidad del serial. Funcionan en la ESP32 Wrover. Las demás placas responden `XX`. El firmware actualiza el DAC a 20 000 muestras por segundo (`LV_GEN_FS`) y exige al menos 10 muestras por periodo, así que la frecuencia máxima es 2 kHz. Estos valores salen de la implementación y todavía no están medidos en hardware, el comando `D2` informa los reales.

| Comando | Función | Bytes enviados | Respuesta |
|---|---|---|---|
| `D0` | Iniciar o cambiar la onda | `D0 canal forma f3 f2 f1 f0 amp off duty` | `AA` o `XX` (usa `CMD2.vi`) |
| `D1` | Detener, el DAC queda en 0 | `D1 canal` | `AA` o `XX` (usa `CMD2.vi`) |
| `D2` | Estado | `D2 canal` | Línea `activo,forma,mHz,fs,mHzMax` (usa `CMDLinea.vi`) |

- `forma` es 0 senoidal, 1 triangular, 2 cuadrada y 3 diente de sierra.
- `f3 f2 f1 f0` es la frecuencia en milihertz como entero de 32 bits, byte más significativo primero. Por ejemplo, 1 Hz es 1000, o sea `00 00 03 E8`.
- `amp` es la amplitud pico a pico y `off` el centro de la onda, ambos en cuentas del DAC de 0 a 255 (voltaje = cuentas × Vref / 255). Si la onda se sale de 0 a 255 se satura.
- `duty` va de 1 a 99 y solo se usa en la cuadrada.
- `D0` con la onda ya activa cambia los parámetros sin reiniciar la fase.
- `XX` significa canal sin DAC, forma inválida o frecuencia fuera de rango (menos de 1 mHz o más del máximo que informa `D2`).
- En `D2`, `mHz` es la frecuencia real lograda (el paso de fase es entero, así que puede diferir un poco de la pedida), `fs` las muestras por segundo y `mHzMax` la frecuencia máxima aceptada. Con un canal inválido responde `-2`.
- Mientras el generador está activo, no escribas en ese mismo canal con el comando `06`, o se pelean por el DAC. Detén primero con `D1`.

## Ejemplos de trama

Todos los bytes en hexadecimal. `F0` es un solo byte, no se separa en `F` y `0`. La respuesta `AA` son los bytes `41 41` y `XX` son `58 58`. La lectura digital contesta `A1` o `A0` en ASCII, o sea `41 31` o `41 30`. La última columna dice qué VI interno usar para enviarlo.

| Qué hace | Se envía | Respuesta | VI interno |
|---|---|---|---|
| Digital write, canal 0 en alto | `01 00 01` | `AA` | `CMD2` |
| Digital read, canal 2 | `02 02 00` | `A1` o `A0` | `CMD2` |
| NeoPixel, toda la tira en rojo | `03 FF 00 00` | `AA` | `CMD2` |
| NeoPixel, píxel 5 en verde | `04 05 00 FF 00` | `AA` | `CMD2` |
| Analog read, canal 0 | `05 00` | `2048` y salto de línea | `CMDLinea` |
| Analog write (DAC), canal 0 a la mitad | `06 00 80` | `AA` | `CMD2` |
| PWM, canal 0 al 50 % | `07 00 80` | `AA` | `CMD2` |
| Servo, canal 0 a 90 grados | `08 00 5A` | `AA` | `CMD2` |
| LCD en 0x27, columna 0, fila 1, texto `Hola` | `09 27 00 01 04 48 6F 6C 61` | `AA` | `CMD2` |
| NeoPixel, cambiar a la opción de pin 1 | `0A 01` | `AA` | `CMD2` |
| Identidad | `EF` | línea `LV,...` | `CMDLinea` |
| Ping | `F0` | `AA` | `CMD2` |
| Generador, seno, canal 0, 1 Hz, amp 200, off 128, duty 50 | `D0 00 00 00 00 03 E8 C8 80 32` | `AA` | `CMD2` |
| Generador, parar canal 0 | `D1 00` | `AA` | `CMD2` |
| Generador, estado canal 0 | `D2 00` | línea de estado | `CMDLinea` |
| WiFi, guardar SSID `lab` y clave `12345678` | `C1 03 08 6C 61 62 31 32 33 34 35 36 37 38` | `AA` | `CMD2` |
| WiFi y FTP, estado | `C3` | línea de estado | `CMDLinea` |

En el LCD, `27` es la dirección I2C tal cual y `04` es el largo del texto. En el generador, 1 Hz son 1000 mHz, o sea `00 00 03 E8`. En `C1`, `03` y `08` son los largos del SSID y de la clave, y después van los dos textos completos en ASCII.

El programa **TLG CLI** (`scripts\Tester.bat`) arma estas tramas y muestra la respuesta en hexadecimal, y sirve para comprobar un comando antes de hacer el VI.

## Construir un comando en LabVIEW

1. Arma un arreglo de bytes (U8) con el comando y sus parámetros.
2. Conviértelo a cadena y envíalo con **VISA Write**.
3. Lee la respuesta con **VISA Read**: 2 bytes en los comandos normales, o hasta el salto de línea (caracter terminador 10, 256 bytes, timeout de 1000 ms) en analógico, identidad y estado.

Los VIs internos `Interno\CMD2.vi` (lee 2 bytes) y `Interno\CMDLinea.vi` (lee hasta el salto de línea) ya hacen esto. Si escribes los bytes a mano en controles numéricos, recuerda que `F0` en hexadecimal es un solo valor: no lo separes en `F` y `0`.

Los códigos de VISA `0x3FFF0005` y `0x3FFF0006` son advertencias, no errores: indican que la lectura terminó por el caracter terminador o por el conteo máximo.
