# Funciones Disponibles

[English](./Available_Functions)

Los VIs del paquete aparecen en las paletas de LabVIEW, agrupados en tres carpetas. Todos devuelven un **error** que conviene conectar o revisar.

| Paleta | VIs |
|---|---|
| `Funciones_Basicas` | `Open_ESP`, `Close_ESP`, `Digital_Write`, `Digital_Read`, `analog_read`, `DAC`, `PWM_Write` |
| `Funciones_Especiales` | `Servo`, `LCD_I2C`, `NP_Control`, `NPI_Control`, `Acelerometro`, `Generador de funciones`, `report_gen`, `report_view` |
| `Funciones_AUX` | `3D_box`, `Signal_Gen` (apoyo para los ejemplos) |

Las funciones que hablan con la placa mandan un comando del [protocolo](./Comunicación-LabVIEW-ESP32). Las demás se calculan solo en LabVIEW.

Todos los VIs funcionan igual con cualquier placa del [catálogo](./Hardware_compatible). Cuando una placa no puede hacer algo (por ejemplo el DAC en un UNO), el comando responde error y el VI lo reporta en la salida de error.

---

## Funciones básicas

### Open_ESP

Abre la conexión serie (VISA) con la placa a 115200 baudios. Debe llamarse **al inicio** de cualquier aplicación.

- **Entrada:** recurso VISA (el puerto de la placa).
- **Salida:** referencia de la sesión VISA y error.
- **Comando:** ninguno (es una función de LabVIEW).

### Close_ESP

Cierra la conexión y libera el puerto. Debe llamarse **al terminar**: si no, el puerto queda ocupado y no se podrá cargar firmware ni abrir otro VI.

- **Entrada:** referencia de la sesión VISA.
- **Comando:** ninguno.

### Digital_Write

Pone un pin en nivel alto o bajo. Sirve para LEDs, relés o cualquier salida digital.

- **Entrada:** sesión VISA, pin, estado (verdadero = HIGH, falso = LOW).
- **Comando:** `0x01`. Respuesta `AA`.

### Digital_Read

Lee el nivel de un pin. Sirve para botones, interruptores o señales digitales.

- **Entrada:** sesión VISA, pin.
- **Salida:** estado (verdadero = HIGH).
- **Comando:** `0x02`. Respuesta `A` + `'0'`/`'1'`.

### analog_read

Lee un pin analógico. El valor es **siempre de 0 a 4095**, sea cual sea la placa.

- **Entrada:** sesión VISA, pin analógico.
- **Salida:** valor leído (0–4095). Devuelve `-1` si el pin no se puede leer (ADC2 con el radio ESP-NOW encendido).
- **Comando:** `0x05`. Respuesta: número en texto.
- **Nota:** el ADC del ESP32 no es lineal cerca de 0 V y de 3.3 V. Para medir con precisión, calibra con dos puntos conocidos.

### DAC

Salida analógica real (0–255, equivale a 0–3.3 V). Solo existe en el **GPIO 26** del ESP32 clásico (WROOM/WROVER).

- **Entrada:** sesión VISA, pin, valor (0–255).
- **Comando:** `0x06`. Respuesta `AA`, o `XX` si la placa no tiene DAC o el pin no es el 26.

### PWM_Write

Genera una señal PWM de 8 bits. Sirve para brillo de LEDs y velocidad de motores.

- **Entrada:** sesión VISA, pin, duty (0–255; 255 = 100 %).
- **Comando:** `0x07`. Respuesta `AA`.
- **Nota:** en ESP32 se usa PWM por hardware a 1000 Hz. En Arduino AVR el pin debe ser uno con `~`.

---

## Funciones especiales

### Servo

Posiciona un servomotor. El pulso va de 500 a 2400 µs, y el ángulo se limita a 210°.

- **Entrada:** sesión VISA, pin, ángulo (0–210).
- **Comando:** `0x08`. Respuesta `AA`.
- **Nota:** alimenta el servo con una fuente externa de 5 V y GND común; no desde la placa.

### LCD_I2C

Escribe texto en una pantalla LCD 16×2 por I2C.

- **Entrada:** sesión VISA, dirección I2C (normalmente `0x27` o `0x3F`), columna, fila y texto (máximo 16 caracteres).
- **Comando:** `0x09`. Respuesta `AA`.

### NP_Control

Pone el **mismo color** en todos los pixeles de una tira NeoPixel (hasta 16).

- **Entrada:** sesión VISA, color RGB.
- **Comando:** `0x03`. Respuesta `AA`.
- **Nota:** el pin de datos depende de la placa (GPIO 25 en ESP32, pin 6 en UNO). Ver [Hardware compatible](./Hardware_compatible).

### NPI_Control

Cambia el color de **un solo pixel**; los demás no se tocan.

- **Entrada:** sesión VISA, índice (0–15), color RGB.
- **Comando:** `0x04`. Respuesta `AA`, o `XX` si el índice es 16 o mayor.

### Acelerometro

Lee los tres ejes de un acelerómetro analógico tipo **ADXL335** con tres lecturas de `analog_read` y procesa los datos. Se hace por completo en LabVIEW.

### Generador de funciones

Genera ondas (senoidal, cuadrada, triangular, diente de sierra) calculándolas en LabVIEW y enviándolas punto por punto al **DAC**. Por eso necesita una placa con DAC (ESP32 clásico) y su frecuencia está limitada por la velocidad del USB, no por la placa.

### report_gen y report_view

`report_gen` guarda datos adquiridos en un archivo **TDMS**; `report_view` lee y muestra un TDMS existente. Son funciones nativas de LabVIEW y no usan la placa.

---

## Comandos sin VI propio

El firmware tiene comandos que todavía no tienen un VI en el paquete, pero que se pueden usar enviando los bytes directamente (ver [Comunicación](./Comunicación-LabVIEW-ESP32)):

| Comando | Para qué |
|---|---|
| `0xF0` Ping | Comprobar que la placa responde |
| `0xEF` Identidad | Saber qué firmware y variante tiene la placa |
| `0xD1` / `0xD2` / `0xD3` | ESP-NOW: enviar, recibir y fijar canal. Ver [ESP-NOW](./ESP-NOW) |

---

## Resumen de comandos

| Código | Función | VI |
|---|---|---|
| `0x01` | Escritura digital | `Digital_Write` |
| `0x02` | Lectura digital | `Digital_Read` |
| `0x03` | NeoPixel, todos | `NP_Control` |
| `0x04` | NeoPixel, uno | `NPI_Control` |
| `0x05` | Lectura analógica | `analog_read` |
| `0x06` | DAC | `DAC` |
| `0x07` | PWM | `PWM_Write` |
| `0x08` | Servo | `Servo` |
| `0x09` | LCD I2C | `LCD_I2C` |
| `0xEF` | Identidad | — |
| `0xF0` | Ping | — |
| `0xD1`–`0xD3` | ESP-NOW | — |

Para ver cada función en un VI completo, consulta [Ejemplos](./Ejemplos).
