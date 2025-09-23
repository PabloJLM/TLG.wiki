# Ejemplos

***
Esta sección muestra algunos ejemplos útiles para familiarizarse con el uso de **LV_ESP32**.
Cada ejemplo incluye código y una breve explicación de lo que realiza.
***
## Ejemplos basicos

### 1. Hello World (Blink)

Ejemplo para encender y apagar un LED en el GPIO 12 de una placa ESP32.

Objetivo: verificar instalación y comunicación con la placa.

Código: parpadeo cada 2s.

<p align="center">
  <img width="545" height="338" alt="Blink en LabVIEW" src="https://github.com/user-attachments/assets/752231d6-8f2e-4853-9304-a5266697f3d5" />
</p>


### 2. Digital Input Output

Ejemplo para utilizar las funciones de entrada y salida digital en LV_ESP32

Objetivo: permitir leer el estado de un pin digital y controlar la señal de salida en otro pin digital.

Codigo: Realiza una **Digital Read** y luego un **Digital Write** en los pines seleccionados

<p align="center">
 <img width="739" height="362" alt="image" src="https://github.com/user-attachments/assets/2b218999-683e-46a8-aa27-38072f045488" />
</p>

### 3. Analog Input Output

Ejemplo para utilizar las funciones de adquisición y generación analógica en LV_ESP32.

Objetivo: Uso de funciones Analog Read y DAC (Analog Write)

Codigo: Realiza un **Analog Read** en el pin seleccionado luego convierte la lectura de 12 bits a 8 bits para la salida DAC (Analog Write)

<p align="center">
 <img width="1044" height="281" alt="image" src="https://github.com/user-attachments/assets/0d7948e9-1414-4607-a3da-2f586ab2de2c" />
</p>

### 4. Analog Input to PWM

Ejemplo para utilizar las funcion de adquisicion analogica y el control PWM en LV_ESP32.

Objetivo: Uso de funciones Analog Read y PWM Write

Codigo: Realiza un **Analog Read** en el pin seleccionado luego convierte la lectura de 12 bits a 8 bits para la salida PWM

<p align="center">
<img width="826" height="322" alt="image" src="https://github.com/user-attachments/assets/4def1306-3ed2-44f4-b5bb-3decf0b47792" />
</p>

### 5. PWM Output

Ejemplo para utilizar la funcion de control PWM segun el duty cycle en LV_ESP32.

Objetivo: Uso de la funcion PWM Write y de las conversiones en **Labview**

Codigo: Controla la salida PWM en el pin seleccionado, convierte el **Duty cycle** de porcentaje a 8 bits

<p align="center">
 <img width="913" height="273" alt="image" src="https://github.com/user-attachments/assets/7a5ac4b9-da01-4cbe-a0c8-42088a87cad5" />
</p>

## Ejemplos Avanzados

### 1. Analog Logger

Ejemplo para adquirir una señal analógica y generar un reporte utilizando un VI personalizado que guarda los datos en formato TDMS en LV_ESP32.

Objetivo: Uso de Lectura analógica y creación de reporte TDMS

Codigo: Realiza la lectura analogica del pin seleccionado, realiza diferentes conversiones para completar los 3 canales de datos, despues de haber iterado se presiona stop para que luego el VI **Report Gen** genere el reporte TDMS

<p align="center">
 <img width="1020" height="552" alt="image" src="https://github.com/user-attachments/assets/7e710a0a-d096-4b07-a67e-c810223110c7" />
</p>

### 2. LCD Control
Ejemplo para controlar una pantalla LCD con protocolo **I2C**

Objetivo: Uso de el controlador de pantalla LCD para comprender el uso del protocolo de comunicacion I2C

Codigo: Espera un cluster que contiene:
* Direccion I2C de la pantalla
* Columna donde iniciar
* Fila donde iniciar
* Texto a escribir

<p align="center">
 <img width="715" height="295" alt="image" src="https://github.com/user-attachments/assets/813c22c4-7293-4ac2-aa54-f1733995d68a" />
</p>




