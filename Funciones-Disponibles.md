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

---

### Close ESP
**Descripción**: Cierra la conexión serial con la placa ESP32 de manera segura.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)

**Salida**:
- Estado de error

**Uso**: Debe llamarse al finalizar la aplicación para liberar recursos correctamente.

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

---

### PWM Write
**Descripción**: Genera una señal PWM por hardware (LEDC) con duty cycle configurable.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Número de pin (U8)
- Duty cycle (U8: 0-255, donde 255 = 100%)

**Salida**:
- Estado de error

**Uso**: Control de velocidad de motores DC, brillo de LEDs, servomotores.

---

## Funciones Avanzadas

### Accelerometer
**Descripción**: Lee los tres ejes (X, Y, Z) de un acelerómetro analógico tipo ADXL335.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Pin X (U8)
- Pin Y (U8)
- Pin Z (U8)

**Salida**:
- Valor X (I16)
- Valor Y (I16)
- Valor Z (I16)
- Estado de error

**Uso**: Detección de orientación, inclinación o movimiento.

---

### Function Generator
**Descripción**: Genera formas de onda (seno, cuadrada, triangular, diente de sierra) mediante DAC.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Pin DAC (U8: 25 o 26)
- Tipo de onda (Enum)
- Frecuencia (Double)
- Amplitud (Double)

**Salida**:
- Estado de error

**Uso**: Generación de señales de prueba, osciladores, síntesis de audio básica.

---

### LCD I2C
**Descripción**: Controla una pantalla LCD con protocolo I2C (16x2 o 20x4).

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Dirección I2C (U8, típicamente 0x27 o 0x3F)
- Columna inicial (U8)
- Fila inicial (U8)
- Texto a mostrar (String)

**Salida**:
- Estado de error

**Uso**: Visualización de datos en tiempo real, interfaces de usuario.

---

### NP Control (NeoPixel Array)
**Descripción**: Controla todos los LEDs de un arreglo NeoPixel simultáneamente.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Pin de datos (U8)
- Número de LEDs (U8)
- Color RGB (Cluster: R, G, B - cada uno U8)

**Salida**:
- Estado de error

**Uso**: Iluminación ambiental, indicadores visuales, efectos de color.

---

### NPI Control (NeoPixel Individual)
**Descripción**: Controla un LED individual dentro de un arreglo NeoPixel.

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Pin de datos (U8)
- Índice del LED (U8)
- Color RGB (Cluster: R, G, B - cada uno U8)

**Salida**:
- Estado de error

**Uso**: Animaciones LED, indicadores secuenciales, patrones personalizados.

---

### Report Gen
**Descripción**: Genera un archivo TDMS con datos adquiridos durante la sesión.

**Parámetros de entrada**:
- Ruta del archivo (String)
- Datos a guardar (Array de Double)
- Nombres de canales (Array de String)
- Propiedades adicionales (Cluster)

**Salida**:
- Estado de error

**Uso**: Registro de datos experimentales, análisis posterior.

---

### Report View
**Descripción**: Lee y visualiza datos desde un archivo TDMS existente.

**Parámetros de entrada**:
- Ruta del archivo (String)
- Canal a leer (String)

**Salida**:
- Datos leídos (Array de Double)
- Propiedades del canal (Cluster)
- Estado de error

**Uso**: Análisis de datos históricos, comparación de experimentos.

---

### Servo
**Descripción**: Controla la posición angular de un servomotor (0-180 grados).

**Parámetros de entrada**:
- Referencia de conexión (VISA Resource)
- Pin de control (U8)
- Ángulo (U8: 0-180)

**Salida**:
- Estado de error

**Uso**: Robótica, mecanismos de posicionamiento, automatización.

---

## Notas importantes

- Todas las funciones devuelven un **Estado de error** que debe verificarse para detectar problemas.
- Las funciones básicas son bloques fundamentales; las avanzadas combinan múltiples operaciones.
- Consulta los [Ejemplos](./Ejemplos) para ver implementaciones prácticas de cada función.
