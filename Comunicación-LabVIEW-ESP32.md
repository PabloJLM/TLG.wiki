# Comunicación LabVIEW ↔ ESP32 (Protocolo Serial USB)

El ESP32 se comunica con LabVIEW a través de **USB (Serial)** usando un **protocolo de comandos**.  
Cada instrucción enviada desde LabVIEW corresponde a una operación en el ESP32, y la respuesta indica el resultado.  

---

## Parámetros de conexión

| Parámetro        | Valor         |
|------------------|---------------|
| Velocidad (baud) | **115200**    |
| Bits de datos    | 8             |
| Paridad          | Ninguna       |
| Stop bits        | 1             |
| Flujo            | Ninguno       |

---

## Formato del protocolo

- El **primer byte** recibido define la instrucción.  
- Dependiendo de la instrucción, pueden recibirse bytes adicionales (parámetros).  
- En algunas funciones el ESP32 responde con:  
  - **'A'** → operación exitosa  
  - **'X'** → error  
  - Un valor o conjunto de bytes (ej. lectura analógica).  

---

## Instrucciones soportadas

| Código (hex) | Descripción | Parámetros enviados | Respuesta ESP32 |
|--------------|-------------|----------------------|-----------------|
| `0x01` | Escritura digital | `pin`, `val (0/1)` | `'A'` |
| `0x02` | Lectura digital | `pin`, `dummy` | `'0'` o `'1'` |
| `0x03` | Set color RGB en todos los NeoPixels | `R`, `G`, `B` | `'A'` |
| `0x04` | Set color RGB en un NeoPixel específico | `index`, `R`, `G`, `B` | `'A'` o `'X'` |
| `0x05` | Lectura analógica (ADC) | `pin` | 2 bytes (`MSB`, `LSB`) |
| `0x06` | Escritura analógica DAC (pins 25 o 26) | `pin`, `val (0–255)` | `'A'` o `'X'` |
| `0x07` | PWM por hardware (LEDC) | `pin`, `duty (0–255)` | `'A'` |
| `0x08` | Control de servo (0-210 grados) | `pin`, `ángulo (0–210)` | ninguna |
| `0x09` | Escritura en LCD I2C | `dirección`, `col`, `fila`, `texto\n` | `'A'` |
| `0xF0` | Ping / keep-alive | — | `'A'` |

---

## Detalles de las instrucciones

### 0x01 - Digital Write
Configura un pin como salida y establece su estado.

**Bytes enviados**:
1. `0x01` (instrucción)
2. Número de pin (0-39)
3. Valor: `0` = LOW, `1` = HIGH

**Respuesta**: `'A'`

---

### 0x02 - Digital Read
Configura un pin como entrada y lee su estado.

**Bytes enviados**:
1. `0x02` (instrucción)
2. Número de pin (0-39)
3. Byte dummy (ignorado)

**Respuesta**: `'0'` (LOW) o `'1'` (HIGH)

---

### 0x03 - NeoPixel All
Establece el mismo color RGB para todos los LEDs NeoPixel.

**Bytes enviados**:
1. `0x03` (instrucción)
2. Rojo (0-255)
3. Verde (0-255)
4. Azul (0-255)

**Respuesta**: `'A'`

**Nota**: El pin y número de LEDs están predefinidos en el firmware (pin 25, 3 LEDs).

---

### 0x04 - NeoPixel Individual
Establece el color RGB de un LED específico en el arreglo.

**Bytes enviados**:
1. `0x04` (instrucción)
2. Índice del LED (0-2)
3. Rojo (0-255)
4. Verde (0-255)
5. Azul (0-255)

**Respuesta**: 
- `'A'` si el índice es válido (0-2)
- `'X'` si el índice está fuera de rango

---

### 0x05 - Analog Read
Lee un valor analógico del ADC (12 bits).

**Bytes enviados**:
1. `0x05` (instrucción)
2. Número de pin ADC

**Respuesta**: 2 bytes
- Byte 1: MSB (bits 11-8)
- Byte 2: LSB (bits 7-0)
- Valor combinado: 0-4095

---

### 0x06 - DAC Write
Escribe un valor analógico en los pines DAC (solo pines 25 o 26).

**Bytes enviados**:
1. `0x06` (instrucción)
2. Número de pin (25 o 26)
3. Valor (0-255)

**Respuesta**: 
- `'A'` si el pin es 25 o 26
- `'X'` si el pin es inválido

---

### 0x07 - PWM Write
Genera una señal PWM con duty cycle especificado.

**Bytes enviados**:
1. `0x07` (instrucción)
2. Número de pin
3. Duty cycle (0-255)

**Respuesta**: `'A'`

**Configuración**: Frecuencia 1000 Hz, resolución 8 bits, canal 0 de LEDC.

---

### 0x08 - Servo Control
Controla la posición de un servomotor.

**Bytes enviados**:
1. `0x08` (instrucción)
2. Número de pin
3. Ángulo (0-210 grados)

**Respuesta**: ninguna

**Nota**: El ángulo se limita automáticamente a 210° máximo. Rango de pulso: 500-2400 µs.

---

### 0x09 - LCD I2C Write
Escribe texto en una pantalla LCD I2C.

**Bytes enviados**:
1. `0x09` (instrucción)
2. Dirección I2C (típicamente 0x27 o 0x3F)
3. Columna inicial (0-15)
4. Fila inicial (0-1)
5. Texto (terminado con `\n`)

**Respuesta**: `'A'`

**Nota**: La LCD se inicializa automáticamente como 16x2. Los valores de columna y fila se limitan a rangos seguros.

---

### 0xF0 - Ping
Verifica que la conexión esté activa.

**Bytes enviados**:
1. `0xF0` (instrucción)

**Respuesta**: `'A'`

---

## Ejemplos de comunicación

### Ejemplo 1: Escribir pin 2 en HIGH
```
LabVIEW envía:  0x01 0x02 0x01
ESP32 responde: 'A'
```

### Ejemplo 2: Leer pin 4
```
LabVIEW envía:  0x02 0x04 0x00
ESP32 responde: '0' o '1'
```

### Ejemplo 3: Leer ADC del pin 34
```
LabVIEW envía:  0x05 0x22 (34 en decimal)
ESP32 responde: 0x0F 0xA0 (ejemplo: 4000 en decimal)
```

### Ejemplo 4: Controlar servo en pin 18 a 90 grados
```
LabVIEW envía:  0x08 0x12 0x5A (18, 90 en decimal)
ESP32 responde: (ninguna respuesta)
```

### Ejemplo 5: Encender todos los NeoPixels en rojo
```
LabVIEW envía:  0x03 0xFF 0x00 0x00
ESP32 responde: 'A'
```

---

## Notas importantes

- El protocolo es **extensible**: se pueden añadir nuevas instrucciones según la aplicación.  
- Se recomienda usar siempre **timeout en LabVIEW** para evitar bloqueos si no hay respuesta.  
- Las instrucciones que no devuelven respuesta (como servo) se ejecutan de forma asíncrona.
- El ESP32 espera a recibir todos los bytes necesarios antes de ejecutar la instrucción.
- Los valores fuera de rango se limitan o generan error según la función.

---

## Diagrama de flujo de comunicación

```
[LabVIEW] --> [Byte 0: Instrucción] --> [ESP32]
          --> [Byte 1-N: Parámetros] --> [ESP32]
          
[ESP32] --> [Procesa instrucción]
        --> [Ejecuta acción]
        --> [Envía respuesta (si aplica)] --> [LabVIEW]
```

---

## Manejo de errores

- **Sin respuesta**: Verificar conexión serial, timeout adecuado (recomendado: 1000 ms).
- **Respuesta 'X'**: Parámetro fuera de rango (ej. pin DAC inválido, índice NeoPixel inválido).
- **Valores incorrectos**: Verificar el orden y cantidad de bytes enviados.
