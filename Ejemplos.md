# Ejemplos

[English](./Examples)

Los ejemplos están en la carpeta `Ejemplos` del proyecto, separados en `Basicos` y `Avanzados`. Todos comparten la misma distribución del panel: recurso VISA, controles, indicadores y botón de Stop.

## Antes de ejecutar un ejemplo

1. Carga el firmware en la placa ([Configuración de Hardware](./Configuración-de-Hardware)).
2. En el control de **recurso VISA** elige el puerto de tu placa.
3. Elige el **canal**. Los ejemplos usan números de canal, no pines: el mismo ejemplo sirve en cualquier placa, y solo cambia a qué pin corresponde cada canal (ver [Hardware compatible](./Hardware_compatible)).
4. Cierra el VI con su botón de **Stop**, no con el botón de abortar, para que el puerto se libere.

## Ejemplos básicos

Carpeta `Ejemplos\Basicos`.

| Archivo | Objetivo |
|---|---|
| `Digital_Write_Ex.vi` | Encender y apagar una salida digital (por ejemplo, un LED) |
| `Digital_Read_Ex.vi` | Leer el estado de una entrada digital (por ejemplo, un botón) |
| `Digital_Input_Output_Ex.vi` | Leer una entrada digital y reflejarla en una salida digital |
| `Analog_Read_Ex.vi` | Leer una entrada analógica (por ejemplo, un potenciómetro) y mostrar las cuentas (0 a 4095, o 0 a 1023 en Uno y Nano) |
| `Analog_Write_Ex.vi` | Escribir un valor de 0 a 255 en la salida analógica (solo placas con DAC) |
| `Analog_Input_Output_Ex.vi` | Leer una entrada analógica y reproducirla en la salida analógica |
| `PWM_Write_Ex.vi` | Controlar el ciclo de trabajo de una salida PWM (por ejemplo, el brillo de un LED) |

## Ejemplos avanzados

Carpeta `Ejemplos\Avanzados`.

| Archivo | Objetivo |
|---|---|
| `Servo_Control_Ex.vi` | Mover un servo a un ángulo de 0 a 180 grados |
| `Neopixel_Control_Ex.vi` | Controlar toda una tira NeoPixel con un selector de color |
| `Neopixel_Control_Individual_Ex.vi` | Controlar un solo píxel de la tira, eligiendo cuál |
| `LCD_I2C_Ex.vi` | Escribir texto en una pantalla LCD I2C de 16x2 |
| `Analog_to_PWM_Ex.vi` | Convertir una lectura analógica en una señal PWM |
| `Analog_Logger_Ex.vi` | Registrar una señal analógica en el tiempo |
| `Function_Generator_Ex.vi` | Generar una señal (seno, cuadrada, etc.) en una salida de la placa |
| `Board_Info_Ex.vi` | Consultar la identidad de la placa y su cantidad de canales |

## Qué conectar

Los ejemplos que mueven o leen algo externo necesitan un componente. Los que no aparecen aquí (por ejemplo `Board_Info_Ex.vi`) solo necesitan la placa.

| Ejemplo | Componente |
|---|---|
| `Digital_Write_Ex`, `PWM_Write_Ex` | LED con resistencia de 220 a 330 ohmios |
| `Digital_Read_Ex` | Botón o interruptor |
| `Analog_Read_Ex`, `Analog_Logger_Ex` | Potenciómetro u otro sensor de 0 V a Vref |
| `Servo_Control_Ex` | Servo con fuente externa de 5 V y tierra común |
| `Neopixel_Control_Ex`, `Neopixel_Control_Individual_Ex` | Tira NeoPixel con fuente externa y tierra común |
| `LCD_I2C_Ex` | LCD 16x2 con módulo I2C |

Las entradas analógicas aceptan de 0 V a Vref (3.3 V en ESP32 y Nucleo, 5 V en Uno y Nano). Nunca apliques más voltaje ni voltajes negativos.

## Notas

- **Salida analógica (DAC):** solo la tienen el ESP32 clásico y la Nucleo F303K8. En las demás placas responde `XX`.
- **Servo y NeoPixel:** revisa en [Hardware compatible](./Hardware_compatible) a qué pin corresponde el canal en tu placa y cómo alimentar el servo o la tira (fuente externa con tierra común).
- **LCD:** la dirección I2C suele ser 0x27 o 0x3F.

## Desarrollo de ejemplos propios

Si necesitas enviar un comando que no tiene VI, usa `Interno\CMD2.vi` (respuesta de 2 bytes) o `Interno\CMDLinea.vi` (respuesta hasta el salto de línea) con los bytes del protocolo ([Comunicación](./Comunicación-LabVIEW-ESP32)).

## Ejemplos sin LabVIEW

[MiLOVIP](./MiLOVIP) trae 21 instrumentos de ejemplo hechos con bloques, que corren en el simulador y en la placa. Replican los ejemplos de LabVIEW (entradas y salidas digitales y analógicas, PWM, servo, NeoPixel, LCD, generador de funciones, información de la placa) y añaden gráficas: osciloscopio de 2 canales, curvas XY.

Ver también: [Funciones Disponibles](./Funciones-Disponibles) y [FAQ](./FAQ)
