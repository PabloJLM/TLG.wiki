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
| `0x01` | Escritura digital | `pin`, `val (0/1)` | `'A'` (ok) |
| `0x02` | Lectura digital | `pin`, dummy | `'0'` o `'1'` |
| `0x03` | Set color RGB en todos los NeoPixels | `R`, `G`, `B` | `'A'` |
| `0x04` | Set color RGB en un NeoPixel específico | `index`, `R`, `G`, `B` | `'A'` o `'X'` |
| `0x05` | Lectura analógica (ADC) | `pin` | 2 bytes (`MSB`, `LSB`) |
| `0x06` | Escritura analógica DAC (pins 25 o 26) | `pin`, `val (0–255)` | `'A'` o `'X'` |
| `0x07` | PWM por hardware (LEDC) | `pin`, `duty (0–255)` | `'A'` |
| `0xF0` | Ping / keep-alive | — | `'A'` |
| `0xF1` | Estado de conexión WiFi | — | `'A'` si conectado, `'X'` si no |
| `0xF2` | Cancelar suscripción MQTT | — | — |

---

## Ejemplo de comunicación

**LabVIEW envía (escribir pin 2 en HIGH):** 0x01 0x02 0x01
**ESP32 responde:**  'A'


---

## Notas

- El protocolo es **extensible**: se pueden añadir nuevas instrucciones según la aplicación.  
- Los comandos `A<ip> <topic> <msg>` y `B<ip> <topic>` permiten publicar/suscribirse vía MQTT, aunque son experimentales.  
- Se recomienda usar siempre **timeout en LabVIEW** para evitar bloqueos si no hay respuesta.  
 
