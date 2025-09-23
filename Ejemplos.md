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

### 3. Neopixel Control

Ejemplo para controlar la iluminación de tres LEDs Neopixel utilizando un Color Box en LV_ESP32

Objetivo: Uso del control de Color Box en labview y comprension del espacio de color RGB

Codigo: Usando el VI NeoPixels controla 3 LEDs ubicacos en el pin 25, utiliza un controlador tipo color box

<p align="center">
<img width="471" height="207" alt="image" src="https://github.com/user-attachments/assets/34d612cb-b638-40cb-a521-2b0436d954bc" />
</p>

### 4. Neopixel Select

Ejemplo para controlar la uno de tres LEDs Neopixel utilizando un Color Box y un selector de LED en LV_ESP32

Objetivo: Uso de los indices de los Neopixel, el control de Color Box en labview y comprension del espacio de color RGB

Codigo: Usando el VI Neopixel controla el color de un LED segun el indice dado permitiendo asignar un color a un LED específico de manera dinámica.

<p align="center">
 <img width="523" height="237" alt="image" src="https://github.com/user-attachments/assets/a567a7ac-69bc-4df8-a3b0-ebbf0fcc42f9" />
</p>

### 5. Accelerometer 3D
Ejemplo para adquirir y visualizar las señales de un acelerómetro analógico tipo ADXL335 en LV_ESP32

Objetivo: Realizar multiples lecturas analogicas, aprender a utilizar un acelerometro analogico y aprender el uso de 3D picture en labview

Codigo: Realiza las 3 lecturas una por una de los 3 ejes del acelerometro, pasa las lecturas a un sub VI que se encarga del procesamiento de datos, luego pasa los datos procesados a un sub VI que construye una imagen 3D

<p align="center">
 <img width="873" height="439" alt="image" src="https://github.com/user-attachments/assets/e737013d-0394-4c7d-b871-43ab678d7ee3" />
</p>

### 6. Servo Control

Ejemplo para controlar la posición de un servomotor en LV_ESP32, permitiendo asignar un ángulo de rotación entre 0° y 180° y actualizar su posición en tiempo real.

Objetivo: Controlar un servomotor, aprender acerca de los tiempos de pulso requeridos en un servomotor 

Codigo: Recibe el pin y el angulo en el que se desea colocar el servomotor 

<p align="center">
<img width="559" height="224" alt="image" src="https://github.com/user-attachments/assets/e14db0b1-674d-4a26-a4a6-c357cd7ba699" />
</p>

## Seccion de desarrollador

Ejemplo: Envío y recepción de datos por Serial (3 bytes)

Este ejemplo muestra cómo construir y enviar una instrucción de 3 bytes en formato hexadecimal mediante el puerto serial en LV_ESP32, y cómo recibir un byte de respuesta. Está diseñado para depuración avanzada o para desarrollar nuevos VIs siguiendo un protocolo específico.

Funcionamiento del protocolo:
* Byte 0 -> instruccion
* Byte 1 -> pin a usar
* Byte 2 -> valor a escribir (dejar en 0 para lecturas) 

**Nota: Este ejemplo demuestra cómo funciona el protocolo y no se recomienda para usuarios sin experiencia, ya que un uso incorrecto podría generar errores o comportamientos inesperados.**

<p align="center">
<img width="1161" height="574" alt="image" src="https://github.com/user-attachments/assets/3843387c-2dee-4378-a94f-5b8924e31f7e" />
</p>

