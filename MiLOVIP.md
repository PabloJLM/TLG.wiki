# MiLOVIP, editor visual de bloques

[English](./MiLOVIP_English)

**MiLOVIP** es un editor visual en Python, con la idea de LabVIEW, para armar instrumentos que hablan con la placa sin escribir código. Se abre con `scripts\MiLOVIP.bat` (ver [Herramientas de escritorio](./Herramientas)).

## Qué es un instrumento

Cada instrumento tiene dos vistas, que se alternan con el botón **Panel y Diagrama**.

- **Panel frontal.** Es lo que ve quien usa el instrumento. Tiene controles (perillas, deslizadores, interruptores) e indicadores (números, LED, medidores, barras y gráficas) en una cuadrícula que se puede reorganizar. También hay controles e indicadores de arreglos numéricos, booleanos y de texto. El control y la pantalla numéricos eligen su representación en las propiedades, Double, Entero (I32) o Byte (U8). El entero redondea y el byte limita de 0 a 255.
- **Diagrama de bloques.** Es la lógica. Se arrastran bloques desde la paleta y se cablean de terminal a terminal. Al pasar el mouse sobre un bloque o una terminal, la ayuda contextual explica qué hace.

Un instrumento se guarda en un archivo `.cami`. Se ejecuta con **Ejecutar** y se detiene con **Abortar**. El **Monitor del protocolo** muestra los comandos enviados en hexadecimal y las respuestas de la placa, lo cual sirve para entender qué manda cada bloque.

## Capturas

La pantalla de inicio de MiLOVIP:

<p align="center"><img alt="Inicio de MiLOVIP" src="./imgs/herramientas/milovip_inicio.png" /></p>

Un mismo instrumento tiene dos vistas. Esta es el **panel frontal** y el **diagrama de bloques** de un ejemplo sencillo (Prender un LED):

<p align="center"><img alt="Panel frontal" src="./imgs/herramientas/milovip_led_panel.png" /></p>
<p align="center"><img alt="Diagrama de bloques" src="./imgs/herramientas/milovip_led_diagrama.png" /></p>

El ejemplo **Osciloscopio de 2 canales** ejecutándose en el simulador, con el Monitor del protocolo abajo:

<p align="center"><img alt="Osciloscopio en ejecución" src="./imgs/herramientas/milovip_osciloscopio_ejecutando.png" /></p>

El **Generador de funciones (DAC)**, su panel y su diagrama con un While Loop:

<p align="center"><img alt="Panel del generador" src="./imgs/herramientas/milovip_generador_panel.png" /></p>
<p align="center"><img alt="Diagrama del generador" src="./imgs/herramientas/milovip_generador_diagrama.png" /></p>

Un ejemplo con estructura **Case** (manual y automático):

<p align="center"><img alt="Diagrama con Case" src="./imgs/herramientas/milovip_case_diagrama.png" /></p>

## Bloques

La paleta tiene 77 elementos agrupados por categoría.

| Categoría | Contenido |
|---|---|
| **TLG** | Abrir y Cerrar puerto, escribir y leer digital, leer analógico, escribir analógico (DAC), generador DAC y detenerlo, PWM, servo, NeoPixel (toda la tira o un píxel), pin de NeoPixel, estado del generador DAC y LCD |
| **Diagnóstico** | Ping, con tiempo de respuesta, e identidad de la placa |
| **WiFi y FTP** | Guardar WiFi, conectar, desconectar, estado, guardar usuario de FTP y encender el FTP con la SD. Solo con el firmware ONLINE |
| **Numérico** | Constante, sumar, restar, multiplicar, dividir, valor absoluto, raíz, redondear, aleatorio, escalar (m·x + b) y mapear rango |
| **Comparación** | Mayor, menor, mayor o igual, menor o igual, igual, distinto, en rango y seleccionar |
| **Booleano** | Constante, AND, OR, XOR y NOT |
| **Arreglos** | Tamaño, índice, promedio, máximo, mínimo y agregar |
| **Tiempo** | Esperar (ms) y tiempo transcurrido |
| **Texto** | Constante, número a texto y concatenar |
| **Archivo** | Escribir CSV |
| **Estructuras** | While Loop, For Loop y Case, con shift registers y túneles |

Los bloques de la placa se conectan con el cable **sesión**, que sale de Abrir puerto. Ese cable también marca el orden en que se ejecutan los comandos. Los cables cambian de color según el tipo de dato.

El bloque Abrir puerto acepta un puerto serie, la opción **SIM** para usar la placa simulada, o el puerto definido en el proyecto.

## Ejemplos

En **Archivo, Ejemplos** hay 21 instrumentos listos para abrir y ejecutar, agrupados como los de LabVIEW. Cada uno trae una nota con las conexiones que necesita.

| Grupo | Ejemplos |
|---|---|
| Básicos | Leer voltaje, Prender un LED, Leer una entrada digital, Entrada digital a salida digital, Leer analógico (cuentas y voltaje), Escribir analógico (DAC), Entrada analógica a salida analógica, PWM |
| Avanzados | Control de servo, Color en NeoPixel, NeoPixel de un píxel, Texto en LCD I2C, Analógico a PWM, Generador de funciones (DAC), Información de la placa, Data logger CSV |
| Gráficas y estructuras | Osciloscopio de 2 canales, Barrido DAC a curva, Curva DAC vs ADC (XY), Manual y automático (Case), Máquina de estados |

Los de hardware corren en el simulador y en la placa real (elige el puerto en el bloque Abrir puerto).

### Gráficas

- **Plot en el tiempo**: dibuja un valor que llega en cada vuelta del lazo. Con la opción *Una curva por elemento del arreglo* y el bloque **Construir arreglo** dibuja varias señales juntas, cada una de su color.
- **Gráfica de arreglo**: dibuja un arreglo (por ejemplo el que sale de un For Loop). Si recibe un arreglo de arreglos dibuja una curva por cada uno.
- **Gráfica XY**: dibuja Y contra X con dos arreglos del mismo tamaño.

Bloques nuevos: Seno, Coseno, Negativo, Limitar y Construir arreglo.

## Proyectos

Un proyecto es un archivo `.camp` que agrupa varios instrumentos. Guarda el nombre, la placa y el puerto, una lista de instrumentos `.cami` y notas. El botón **Probar conexión** lee la placa y muestra su Vref y los pines de cada canal.

## Opciones

- **Tema** claro, oscuro o personalizado, en el menú Ver.
- **Idioma** español o inglés, en el menú Herramientas.
- **Asociar archivos .cami y .camp** hace que al abrir uno de esos archivos se abra MiLOVIP.
- El menú **Herramientas** abre el TLG Instrument Manager y el TLG Firmware Installer.

## Límites

- MiLOVIP ejecuta el diagrama en la computadora y manda un comando serie por cada bloque de la placa. La velocidad depende del puerto serie, igual que en el TLG Instrument Manager, y no sirve para señales rápidas.
- Los bloques de WiFi y FTP solo se han probado contra el simulador, que imita el firmware ONLINE con valores inventados. La clave del WiFi queda escrita en el archivo del instrumento.
- Solo se ha verificado con la ESP32 Wrover. Ver [Herramientas de escritorio](./Herramientas).
