# Funciones Disponibles

Esta sección muestra las funciones básicas y avanzadas disponibles en el Framework LV_ESP32, orientadas al aprendizaje de instrumentación virtual con LabVIEW y placas ESP32.

---

## Funciones Básicas

### Open ESP
**Descripción**: Abre y configura la conexión serial con la placa ESP32.

**Parámetros de entrada**:
- Puerto COM (String)
- Velocidad de baudios (por defecto: 115200)

**Salida**:
- Referencia de conexión (VISA Resource)
- Estado de error

**Uso**: Esta función debe llamarse al inicio de cualquier aplicación para establecer comunicación con el ESP32.

**Código de instrucción**: N/A (función de LabVIEW)

---

### Close ESP
**Descripción**: Cierra la conexión serial con la placa ESP32 de manera segura.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)

**Salida**:
- Estado de error

**Uso**: Debe llamarse al finalizar la aplicación para liberar recursos correctamente.

**Código de instrucción**: N/A (función de LabVIEW)

---

### Digital Write
**Descripción**: Escribe un estado lógico (HIGH/LOW) en un pin digital específico.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Número de pin (U8)
- Estado a escribir (Boolean: TRUE = HIGH, FALSE = LOW)

**Salida**:
- Estado de error

**Uso**: Control de LEDs, relés, o cualquier salida digital.

**Código de instrucción**: `0x01`

**Protocolo**:
- Byte 0: `0x01`
- Byte 1: número de pin
- Byte 2: valor (0 = LOW, 1 = HIGH)
- Respuesta: `'A'` (confirmación)

---

### Digital Read
**Descripción**: Lee el estado lógico (HIGH/LOW) de un pin digital específico.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Número de pin (U8)

**Salida**:
- Estado del pin (Boolean: TRUE = HIGH, FALSE = LOW)
- Estado de error

**Uso**: Ideal para leer botones, switches o señales digitales.

**Código de instrucción**: `0x02`

**Protocolo**:
- Byte 0: `0x02`
- Byte 1: número de pin
- Byte 2: dummy byte (ignorado)
- Respuesta: `'0'` (LOW) o `'1'` (HIGH)

---

### Analog Read
**Descripción**: Lee el valor analógico de un pin ADC (0-4095, resolución de 12 bits).

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Número de pin ADC (U8)

**Salida**:
- Valor leído (U16: 0-4095)
- Estado de error

**Uso**: Lectura de sensores analógicos, potenciómetros, voltajes.

**Código de instrucción**: `0x05`

**Protocolo**:
- Byte 0: `0x05`
- Byte 1: número de pin
- Respuesta: 2 bytes (MSB primero, LSB segundo)

---

### Analog Write (DAC)
**Descripción**: Genera una señal analógica en los pines DAC del ESP32 (pines 25 o 26).

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Número de pin (U8: solo 25 o 26)
- Valor a escribir (U8: 0-255)

**Salida**:
- Estado de error

**Uso**: Generación de voltajes de referencia o señales analógicas simples.

**Código de instrucción**: `0x06`

**Protocolo**:
- Byte 0: `0x06`
- Byte 1: número de pin (25 o 26)
- Byte 2: valor (0-255)
- Respuesta: `'A'` (éxito) o `'X'` (pin inválido)

---

### PWM Write
**Descripción**: Genera una señal PWM por hardware (LEDC) con duty cycle configurable.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Número de pin (U8)
- Duty cycle (U8: 0-255, donde 255 = 100%)

**Salida**:
- Estado de error

**Uso**: Control de velocidad de motores DC, brillo de LEDs.

**Código de instrucción**: `0x07`

**Protocolo**:
- Byte 0: `0x07`
- Byte 1: número de pin
- Byte 2: duty cycle (0-255)
- Respuesta: `'A'`

**Nota técnica**: Usa LEDC con frecuencia de 1000 Hz y resolución de 8 bits en el canal 0.

---

## Funciones Avanzadas

### Servo
**Descripción**: Controla la posición angular de un servomotor (0-210 grados).

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Pin de control (U8)
- Ángulo (U8: 0-210)

**Salida**:
- Estado de error (implícito, sin respuesta serial)

**Uso**: Robótica, mecanismos de posicionamiento, automatización.

**Código de instrucción**: `0x08`

**Protocolo**:
- Byte 0: `0x08`
- Byte 1: número de pin
- Byte 2: ángulo (0-210 grados)
- Respuesta: ninguna

**Nota técnica**: El servo se configura con un rango de pulso de 500-2400 µs para permitir un rango extendido de 0-210 grados. El ángulo se limita automáticamente a 210 grados máximo.

---

### LCD I2C
**Descripción**: Controla una pantalla LCD con protocolo I2C (16x2 típicamente).

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Dirección I2C (U8, típicamente 0x27 o 0x3F)
- Columna inicial (U8: 0-15)
- Fila inicial (U8: 0-1)
- Texto a mostrar (String)

**Salida**:
- Estado de error

**Uso**: Visualización de datos en tiempo real, interfaces de usuario.

**Código de instrucción**: `0x09`

**Protocolo**:
- Byte 0: `0x09`
- Byte 1: dirección I2C
- Byte 2: columna (0-15)
- Byte 3: fila (0-1)
- Bytes siguientes: texto terminado en `\n`
- Respuesta: `'A'`

**Nota técnica**: La LCD se inicializa y enciende el backlight automáticamente. Los valores de columna y fila se limitan automáticamente a rangos seguros.

---

### NP Control (NeoPixel Array)
**Descripción**: Controla todos los LEDs de un arreglo NeoPixel simultáneamente con el mismo color.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Color RGB (Cluster: R, G, B - cada uno U8)

**Salida**:
- Estado de error

**Uso**: Iluminación ambiental, indicadores visuales, efectos de color.

**Código de instrucción**: `0x03`

**Protocolo**:
- Byte 0: `0x03`
- Byte 1: valor Rojo (0-255)
- Byte 2: valor Verde (0-255)
- Byte 3: valor Azul (0-255)
- Respuesta: `'A'`

**Nota técnica**: El pin de NeoPixel está predefinido como pin 25 y el número de LEDs es 3 (configurable en el firmware).

---

### NPI Control (NeoPixel Individual)
**Descripción**: Controla un LED individual dentro de un arreglo NeoPixel.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Índice del LED (U8: 0-2)
- Color RGB (Cluster: R, G, B - cada uno U8)

**Salida**:
- Estado de error

**Uso**: Animaciones LED, indicadores secuenciales, patrones personalizados.

**Código de instrucción**: `0x04`

**Protocolo**:
- Byte 0: `0x04`
- Byte 1: índice del LED (0-2)
- Byte 2: valor Rojo (0-255)
- Byte 3: valor Verde (0-255)
- Byte 4: valor Azul (0-255)
- Respuesta: `'A'` (éxito) o `'X'` (índice fuera de rango)

**Nota técnica**: El índice se valida contra el número total de NeoPixels (3). Si el índice es inválido, devuelve error.

---

### Ping (Keep-Alive)
**Descripción**: Verifica que la conexión con el ESP32 esté activa.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)

**Salida**:
- Estado de conexión (Boolean)
- Estado de error

**Uso**: Monitoreo de conexión, diagnóstico de comunicación.

**Código de instrucción**: `0xF0`

**Protocolo**:
- Byte 0: `0xF0`
- Respuesta: `'A'`

---

## Funciones de LabVIEW (Solo Software)

Las siguientes funciones se implementan completamente en LabVIEW y no requieren instrucciones específicas del firmware:

### Accelerometer
**Descripción**: Lee los tres ejes (X, Y, Z) de un acelerómetro analógico tipo ADXL335 usando múltiples llamadas a Analog Read.

**Implementación**: Realiza tres lecturas analógicas secuenciales y procesa los datos.

---

### Function Generator
**Descripción**: Genera formas de onda (seno, cuadrada, triangular, diente de sierra) mediante DAC usando cálculos en LabVIEW.

**Implementación**: LabVIEW calcula los puntos de la onda y los envía secuencialmente mediante DAC Write.

---

### Report Gen
**Descripción**: Genera un archivo TDMS con datos adquiridos durante la sesión.

**Implementación**: Función nativa de LabVIEW para manejo de archivos TDMS.

---

### Report View
**Descripción**: Lee y visualiza datos desde un archivo TDMS existente.

**Implementación**: Función nativa de LabVIEW para lectura de archivos TDMS.

---

## Resumen de Códigos de Instrucción

| Código | Función | Bytes adicionales |
|--------|---------|-------------------|
| `0x01` | Digital Write | pin, valor |
| `0x02` | Digital Read | pin, dummy |
| `0x03` | NeoPixel All | R, G, B |
| `0x04` | NeoPixel Individual | índice, R, G, B |
| `0x05` | Analog Read | pin |
| `0x06` | DAC Write | pin, valor |
| `0x07` | PWM Write | pin, duty |
| `0x08` | Servo Control | pin, ángulo |
| `0x09` | LCD I2C Write | dirección, col, fila, texto |
| `0xF0` | Ping | ninguno |

---

## Notas Importantes

- Todas las funciones devuelven un **Estado de error** que debe verificarse para detectar problemas.
- Las funciones básicas son bloques fundamentales implementados en el firmware del ESP32.
- Las funciones avanzadas combinan múltiples operaciones o se implementan en LabVIEW.
- El firmware usa el formato de color **GRB** para NeoPixels (manejado automáticamente por la biblioteca Adafruit).
- Consulta los [Ejemplos](./Ejemplos) para ver implementaciones prácticas de cada función.
