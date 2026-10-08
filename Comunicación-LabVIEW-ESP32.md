# Comunicación LabVIEW ↔ placa (protocolo serie)

[English](./LabVIEW-ESP32-Communication)

LabVIEW habla con la placa por **USB como puerto serie (VISA)**, con un protocolo binario muy simple: un byte de comando, sus parámetros, y una respuesta corta. Es **el mismo protocolo para todas las placas** (ESP32, Arduino UNO/Nano/MEGA…): el firmware esconde las diferencias de hardware.

Es abierto y mínimo, así que cualquier lenguaje que abra un puerto serie puede hablarlo. Las pruebas del proyecto (`tools/lv_probe.py`) están escritas en Python.

---

## Parámetros de conexión

| Parámetro | Valor |
|---|---|
| Velocidad | **115200** baudios |
| Bits de datos | 8 |
| Paridad | Ninguna |
| Bits de parada | 1 |
| Control de flujo | Ninguno |

---

## Reglas generales

- El **primer byte** es el comando. Después van sus parámetros, con la cantidad fija que indica la tabla.
- La respuesta es de **exactamente 2 bytes**, salvo en tres casos que se indican abajo.
  - Escrituras: `'A'` `'A'` (bien) o `'X'` `'X'` (error).
  - Lecturas digitales: `'A'` y luego el valor.
- **`XX` significa error o "esta placa no puede"**: parámetro fuera de rango, comando desconocido, DAC en una placa sin DAC, o parámetros que no llegaron a tiempo.
- Los parámetros deben llegar con menos de **200 ms** entre un byte y el siguiente. Si no, el firmware responde `XX` y descarta el comando.
- Un comando desconocido responde `XX`.
- Los VIs del paquete siempre hacen la misma secuencia: **limpiar buffer → escribir N bytes → leer 2 bytes**.

### Las tres respuestas que no son de 2 bytes

| Comando | Respuesta |
|---|---|
| `0x05` lectura analógica | Texto ASCII, de longitud variable, terminado en salto de línea |
| `0xEF` identidad | Línea de texto |
| `0xD2` recibir ESP-NOW | Línea de texto |

---

## Tabla de comandos

| Código | Función | Parámetros | Respuesta |
|---|---|---|---|
| `0x01` | Escritura digital | `pin`, `valor` (0/1) | `AA` |
| `0x02` | Lectura digital | `pin`, `dummy` | `A` + `'0'` o `'1'` |
| `0x03` | NeoPixel, todos | `R`, `G`, `B` | `AA` |
| `0x04` | NeoPixel, uno | `índice`, `R`, `G`, `B` | `AA` o `XX` |
| `0x05` | Lectura analógica (ADC) | `pin` | `"0".."4095"` + salto de línea |
| `0x06` | DAC | `pin`, `valor` (0–255) | `AA` o `XX` |
| `0x07` | PWM | `pin`, `duty` (0–255) | `AA` |
| `0x08` | Servo | `pin`, `ángulo` (0–210) | `AA` |
| `0x09` | LCD I2C | `dirección`, `col`, `fila`, `largo`, `texto…` | `AA` |
| `0xEF` | Identidad | ninguno | `LV,<variante>,<versión>,<mac>` |
| `0xF0` | Ping | ninguno | `AA` |
| `0xD1` | ESP-NOW enviar | `mac`(6), `largo`, `datos…` | `AA` o `XX` |
| `0xD2` | ESP-NOW recibir | ninguno | `<mac>,<datos>` o `-` |
| `0xD3` | ESP-NOW canal | `canal` (1–13) | `AA` o `XX` |

Los comandos `0xD1`, `0xD2` y `0xD3` solo existen en las variantes "+ ESP-NOW" del firmware. En las demás responden `XX`.

---

## Detalle de cada comando

### 0x01 · Escritura digital

Pone el pin como salida y le asigna un nivel.

```
envía:    01 [pin] [valor]        valor: 0 = LOW, distinto de 0 = HIGH
responde: 'A' 'A'
```

### 0x02 · Lectura digital

Pone el pin como entrada y lee su nivel. El tercer byte (`dummy`) se ignora pero **debe enviarse**: el comando siempre lleva dos parámetros.

```
envía:    02 [pin] [dummy]
responde: 'A' '0'     (LOW)
          'A' '1'     (HIGH)
```

Los caracteres son ASCII (`0x30` y `0x31`), no los números 0 y 1.

### 0x03 · NeoPixel, todos

Mismo color RGB para todos los pixeles (hasta 16).

```
envía:    03 [R] [G] [B]
responde: 'A' 'A'
```

### 0x04 · NeoPixel, uno

Cambia solo el pixel indicado. Los demás conservan su color.

```
envía:    04 [índice] [R] [G] [B]
responde: 'A' 'A'    si índice < 16
          'X' 'X'    si el índice está fuera de rango
```

El orden de color es GRB (WS2812B); el firmware ya hace la conversión, tú envías RGB. El pin de datos depende de la placa (ver [Hardware compatible](./Hardware_compatible)).

### 0x05 · Lectura analógica

Siempre devuelve un valor de **0 a 4095**, sea cual sea la placa. En un Arduino UNO el ADC es de 10 bits y el firmware escala el valor.

```
envía:    05 [pin]
responde: "2048" + salto de línea          (texto ASCII, longitud variable)
          "-1"   + salto de línea          el pin no se puede leer ahora
```

Responde `-1` en las variantes ESP-NOW cuando el pin pertenece al ADC2 y el radio está encendido.

Es la única lectura cuya respuesta no tiene longitud fija. Por eso el VI de lectura analógica lee hasta el salto de línea, en vez de contar 2 bytes.

### 0x06 · DAC

Salida analógica real. Solo en el ESP32 clásico (WROOM/WROVER) y solo en el **GPIO 26**.

```
envía:    06 [pin] [valor]
responde: 'A' 'A'    ESP32 clásico, pin 26
          'X' 'X'    cualquier otro pin, o placa sin DAC
```

### 0x07 · PWM

Señal PWM de 8 bits. En ESP32 es hardware a 1000 Hz con un canal por pin; en AVR usa `analogWrite` y el pin debe ser uno con `~`.

```
envía:    07 [pin] [duty]         duty: 0 = apagado, 255 = 100 %
responde: 'A' 'A'
```

### 0x08 · Servo

Posiciona un servo con pulso de 500–2400 µs. El ángulo se limita a 210°.

```
envía:    08 [pin] [ángulo]
responde: 'A' 'A'
```

El firmware recuerda el pin del servo: si cambias de pin, suelta el anterior y se conecta al nuevo.

### 0x09 · LCD I2C

Escribe texto en una pantalla 16×2. El texto lleva su **largo por delante** (no termina en salto de línea).

```
envía:    09 [dirección] [col] [fila] [largo] [texto…]
responde: 'A' 'A'
```

- `dirección`: la dirección I2C, normalmente `0x27` o `0x3F`.
- `col` se limita a 0–15, `fila` a 0–1 y `largo` a un máximo de 16 caracteres.
- La pantalla se inicializa sola la primera vez que se usa una dirección y se enciende la luz de fondo.

### 0xEF · Identidad

Pregunta a la placa qué firmware tiene. Existe en todas las variantes.

```
envía:    EF
responde: "LV,ESP32,2.1.0,-"                       placa ESP32 sin radio
          "LV,AVR,2.1.0,-"                          Arduino UNO/Nano/MEGA
          "LV,ESP32-ESPNOW,2.1.0,AA:BB:CC:DD:EE:FF" ESP32 con ESP-NOW
```

Los campos son: `LV`, variante, versión del firmware y MAC (o `-` si la variante no tiene radio). Sirve para que LabVIEW o la interfaz sepa con qué se está hablando.

### 0xF0 · Ping

```
envía:    F0
responde: 'A' 'A'
```

---

## Comandos ESP-NOW

Solo en las variantes "+ ESP-NOW". El detalle de uso está en [ESP-NOW](./ESP-NOW); aquí el formato en el cable.

### 0xD1 · Enviar

```
envía:    D1 [mac0..mac5] [largo] [datos…]       largo ≤ 200
responde: 'A' 'A'    mensaje entregado al radio
          'X' 'X'    largo > 200, parámetros incompletos o el envío falló
```

Para enviar a **todas** las placas a la vez, usa la MAC de difusión `FF:FF:FF:FF:FF:FF`. No hay un comando aparte para broadcast. La primera vez que envías a una MAC, el firmware la registra solo.

### 0xD2 · Recibir

No bloquea: siempre responde de inmediato.

```
envía:    D2
responde: "AA:BB:CC:DD:EE:FF,hola" + salto de línea    hay un mensaje en cola
          "-" + salto de línea                          no hay nada
```

La cola guarda hasta 6 mensajes. Los saltos de línea que vengan dentro del dato se cambian por espacios, para que el mensaje siga siendo una sola línea.

### 0xD3 · Canal del radio

```
envía:    D3 [canal]               canal: 1 a 13
responde: 'A' 'A' o 'X' 'X'
```

Dos placas solo se ven si están en el **mismo canal**.

---

## Ejemplos en el cable

| Quieres… | LabVIEW envía | La placa responde |
|---|---|---|
| Pin 2 en HIGH | `01 02 01` | `AA` |
| Leer el pin 4 | `02 04 00` | `A1` (si está en HIGH) |
| Leer el ADC del pin 34 | `05 22` | `2048` + salto de línea |
| Servo en pin 18 a 90° | `08 12 5A` | `AA` |
| PWM en pin 13 al 50 % | `07 0D 80` | `AA` |
| Todos los NeoPixels en rojo | `03 FF 00 00` | `AA` |
| Escribir "Hola" en la LCD (0x27), columna 0, fila 0 | `09 27 00 00 04 48 6F 6C 61` | `AA` |
| Preguntar identidad | `EF` | `LV,ESP32,2.1.0,-` |
| Ping | `F0` | `AA` |
| Enviar "hi" por ESP-NOW a todos | `D1 FF FF FF FF FF FF 02 68 69` | `AA` |

Puedes ver este protocolo en acción con el ejemplo **Protocol Debug.vi** (ver [Ejemplos](./Ejemplos)).

---

## Notas para quien escribe sus propios VIs

- Usa siempre **timeout** en VISA (mínimo 1000 ms) para no quedarte bloqueado si no hay respuesta.
- El **VISA Read** debe pedir exactamente los bytes que la placa va a mandar: **2** para casi todos los comandos. Si pides más, el VI se queda esperando hasta agotar el timeout. Es la causa más común de que un VI tarde varios segundos. Ver [FAQ](./FAQ#un-vi-tarda-varios-segundos-en-responder).
- Haz un **Flush** del buffer antes de cada escritura.
- La placa procesa **un comando a la vez**. Las lecturas son secuenciales, no simultáneas.
- Para agregar un comando propio, añade un `case` en `firmware.ino` con un código libre y un VI que lo llame. El resto del protocolo no se toca.
