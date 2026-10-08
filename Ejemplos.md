# Ejemplos

[English](./Examples)

Ejemplos útiles para familiarizarse con LV_ESP32. Cada uno indica el archivo, el objetivo y qué hace el diagrama. Los VIs están en la carpeta `Examples` del paquete.

## Antes de ejecutar un ejemplo

1. Carga el firmware en tu placa ([Configuración de Hardware](./Configuración-de-Hardware)).
2. En el control de **recurso VISA** elige el puerto de tu placa.
3. **Revisa los pines**: los ejemplos vienen con pines de ESP32. En un Arduino UNO usa los suyos (ver la tabla en [Hardware compatible](./Hardware_compatible)).
4. Cierra el VI con su botón de **Stop**, no con el botón de abortar: así `Close_ESP` libera el puerto.

---

## Ejemplos básicos

### 1. Hello World (Blink)

**Objetivo:** Verificar la instalación y la comunicación con la placa.

**Qué hace:** Enciende y apaga un LED en un pin digital, con un parpadeo cada 2 s. Ajusta el pin según tu placa (el diagrama usa el GPIO 12 de un ESP32).

<p align="center">
  <img alt="Hello World (Blink)" src="https://github.com/user-attachments/assets/752231d6-8f2e-4853-9304-a5266697f3d5" />
</p>

### 2. Entrada y salida digital

**Archivo:** `Examples\Digital I_O.vi`

**Objetivo:** Leer el estado de un pin digital y controlar la señal de salida en otro.

**Qué hace:** Hace un **Digital_Read** y luego un **Digital_Write** en los pines seleccionados.

<p align="center">
  <img alt="Entrada y salida digital" src="https://github.com/user-attachments/assets/2b218999-683e-46a8-aa27-38072f045488" />
</p>

### 3. Entrada y salida analógica

**Archivo:** `Examples\Analog I_O.vi`

**Objetivo:** Usar las funciones **analog_read** y **DAC**.

**Qué hace:** Lee un pin analógico, convierte la lectura de 12 bits a 8 bits y la escribe en el DAC. **Requiere una placa con DAC** (ESP32 clásico, GPIO 26); en las demás el DAC responde error.

<p align="center">
  <img alt="Entrada y salida analógica" src="https://github.com/user-attachments/assets/0d7948e9-1414-4607-a3da-2f586ab2de2c" />
</p>

### 4. Entrada analógica a PWM

**Archivo:** `Examples\Analog to PWM.vi`

**Objetivo:** Usar **analog_read** y **PWM_Write** juntas.

**Qué hace:** Lee un pin analógico (por ejemplo un potenciómetro), convierte los 12 bits a 8 bits y controla el brillo de un LED con PWM. Funciona en cualquier placa.

<p align="center">
  <img alt="Entrada analógica a PWM" src="https://github.com/user-attachments/assets/4def1306-3ed2-44f4-b5bb-3decf0b47792" />
</p>

### 5. Salida PWM

**Archivo:** `Examples\PWM Output.vi`

**Objetivo:** Usar **PWM_Write** y las conversiones en LabVIEW.

**Qué hace:** Controla la salida PWM de un pin y convierte el ciclo de trabajo de porcentaje a 8 bits.

<p align="center">
  <img alt="Salida PWM" src="https://github.com/user-attachments/assets/7a5ac4b9-da01-4cbe-a0c8-42088a87cad5" />
</p>

## Ejemplos avanzados

### 1. Analog Logger

**Archivo:** `Examples\Analog Logger.vi`

**Objetivo:** Leer una señal analógica y generar un reporte TDMS.

**Qué hace:** Lee el pin analógico, hace distintas conversiones para completar tres canales de datos y, al presionar stop, **report_gen** genera el reporte TDMS.

<p align="center">
  <img alt="Analog Logger" src="https://github.com/user-attachments/assets/7e710a0a-d096-4b07-a67e-c810223110c7" />
</p>

### 2. Control de LCD

**Archivo:** `Examples\LCD Control.vi`

**Objetivo:** Controlar una pantalla LCD y entender la comunicación I2C.

**Qué hace:** Recibe un cluster con: dirección I2C de la pantalla, columna, fila y texto a escribir.

<p align="center">
  <img alt="Control de LCD" src="https://github.com/user-attachments/assets/813c22c4-7293-4ac2-aa54-f1733995d68a" />
</p>

### 3. Control de NeoPixels

**Archivo:** `Examples\Neopixel Control.vi`

**Objetivo:** Controlar la iluminación de una tira NeoPixel con un Color Box y entender el espacio de color RGB.

**Qué hace:** Usa **NP_Control** para poner el mismo color en todos los LEDs de la tira (hasta 16) con un control tipo Color Box. El pin de datos depende de la placa.

<p align="center">
  <img alt="Control de NeoPixels" src="https://github.com/user-attachments/assets/34d612cb-b638-40cb-a521-2b0436d954bc" />
</p>

### 4. Selección de NeoPixel

**Archivo:** `Examples\Neopixel Select.vi`

**Objetivo:** Usar los índices de los NeoPixels, el Color Box y el espacio RGB.

**Qué hace:** Usa **NPI_Control** para cambiar el color de un solo LED según el índice dado, asignando un color a un LED específico de forma dinámica.

<p align="center">
  <img alt="Selección de NeoPixel" src="https://github.com/user-attachments/assets/a567a7ac-69bc-4df8-a3b0-ebbf0fcc42f9" />
</p>

### 5. Acelerómetro 3D

**Archivo:** `Examples\Accelerometer 3D.vi`

**Objetivo:** Hacer varias lecturas analógicas, usar un acelerómetro analógico ADXL335 y aprender el uso de 3D Picture en LabVIEW.

**Qué hace:** Lee uno por uno los tres ejes, pasa las lecturas a un subVI que las procesa y luego a otro que construye una imagen 3D.

<p align="center">
  <img alt="Acelerómetro 3D" src="https://github.com/user-attachments/assets/e737013d-0394-4c7d-b871-43ab678d7ee3" />
</p>

### 6. Control de servo

**Archivo:** `Examples\Servo Control.vi`

**Objetivo:** Controlar un servomotor y aprender cómo funcionan los tiempos de pulso.

**Qué hace:** Recibe el pin y el ángulo (0° a 210°) al que se quiere llevar el servo y actualiza su posición en tiempo real.

<p align="center">
  <img alt="Control de servo" src="https://github.com/user-attachments/assets/e14db0b1-674d-4a26-a4a6-c357cd7ba699" />
</p>

## Sección de desarrollador

### Envío y recepción de bytes por serie

**Archivo:** `Examples\Protocol Debug.vi`

Este ejemplo muestra cómo construir y enviar una instrucción en bytes por el puerto serie y cómo recibir la respuesta. Sirve para depuración avanzada o para desarrollar VIs nuevos siguiendo el protocolo. Todos los comandos están en [Comunicación](./Comunicación-LabVIEW-ESP32).

Estructura de un comando: byte 0 = instrucción, byte 1 = pin, byte 2 = valor (0 en las lecturas). La respuesta son 2 bytes.

**No se recomienda a usuarios sin experiencia: un uso incorrecto puede dar errores o comportamientos inesperados.**

<p align="center">
  <img alt="Protocol Debug" src="https://github.com/user-attachments/assets/3843387c-2dee-4378-a94f-5b8924e31f7e" />
</p>

---

## Otros ejemplos incluidos

- `DAC Output.vi`: salida analógica directa por el DAC (requiere placa con DAC).
- `TDMS Report.vi`: genera y guarda un reporte TDMS.

---

Ver también: [Funciones Disponibles](./Funciones-Disponibles) · [FAQ](./FAQ)
