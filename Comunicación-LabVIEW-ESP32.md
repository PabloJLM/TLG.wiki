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
| `05` | Entrada analógica (AI) | `05 canal` | Texto `0` a `4095` y salto de línea |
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

Todas las placas devuelven el rango de 0 a 4095; en las que tienen ADC de 10 bits el firmware escala el valor.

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

## Construir un comando en LabVIEW

1. Arma un arreglo de bytes (U8) con el comando y sus parámetros.
2. Conviértelo a cadena y envíalo con **VISA Write**.
3. Lee la respuesta con **VISA Read**: 2 bytes en los comandos normales, o hasta el salto de línea (caracter terminador 10, 256 bytes, timeout de 1000 ms) en analógico, identidad y estado.

Los VIs internos `Interno\CMD2.vi` (lee 2 bytes) y `Interno\CMDLinea.vi` (lee hasta el salto de línea) ya hacen esto. Si escribes los bytes a mano en controles numéricos, recuerda que `F0` en hexadecimal es un solo valor: no lo separes en `F` y `0`.

Los códigos de VISA `0x3FFF0005` y `0x3FFF0006` son advertencias, no errores: indican que la lectura terminó por el caracter terminador o por el conteo máximo.
