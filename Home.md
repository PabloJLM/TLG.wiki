# Wiki de LV_ESP32

Español | [English](./Home-English)

<div align="center">
  <img width="800" alt="Universidad Galileo" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

## Qué es LV_ESP32

LV_ESP32 es un framework educativo de código abierto que conecta **LabVIEW** con placas **ESP32**, **Arduino** y **Nucleo** por USB. Un VI de LabVIEW lee y escribe entradas y salidas digitales, analógicas, PWM, servos, NeoPixels y pantallas LCD I2C sin que el estudiante programe la placa.

Lo difícil (firmware, protocolo, herramientas de carga) viene resuelto, y el estudiante se concentra en aprender instrumentación virtual.

El proyecto también trae herramientas de escritorio en Python que usan la misma placa y el mismo protocolo, sin necesidad de LabVIEW. Son el **Hub** (instrumentos virtuales) y **CamiLab** (editor visual de bloques), nombres provisionales, además del programa de carga y las pruebas de la placa. Ver [Herramientas de escritorio](./Herramientas).

## Cómo funciona

```
LabVIEW  --  VISA serie (USB, 115200)  --  placa con el firmware de LV_ESP32
```

Hay un solo protocolo para todas las placas. LabVIEW manda el **número de canal** (canal 0, canal 1, ...) y el firmware lo traduce al pin físico de cada placa. Por eso el mismo ejemplo sirve en cualquier placa: solo se cambia la placa. Los detalles están en [Comunicación LabVIEW y placa](./Comunicación-LabVIEW-ESP32).

## Placas soportadas

| Placa | Variantes de firmware |
|---|---|
| ESP32 Wrover (Welcome Kit) | base y ONLINE |
| Arduino Nano ESP32 | base y ONLINE |
| Nucleo F303K8 | base |
| Arduino Uno | base |
| Arduino Nano | base |

La **variante ONLINE** agrega WiFi, servidor FTP y tarjeta SD (solo en ESP32). La tabla de canales y pines de cada placa está en [Hardware compatible](./Hardware_compatible).

## Funciones

- Entrada y salida digital
- Entrada analógica (siempre de 0 a 4095, en todas las placas)
- Salida analógica (DAC real, donde la placa lo tiene)
- Generador de funciones por hardware en el DAC (solo en la ESP32 Wrover)
- PWM a 1 kHz
- Servo de 0 a 180 grados
- NeoPixels (todos a la vez o uno por uno)
- Pantalla LCD I2C de 16x2
- Identificación de la placa y su cantidad de canales
- Solo en ONLINE: WiFi, FTP y tarjeta SD

## Herramientas de escritorio

Programas en Python que se abren con un doble clic en `scripts`. Los nombres Hub y CamiLab son provisionales.

| Herramienta | Qué hace |
|---|---|
| [Hub](./Hub) | Multímetro, osciloscopio, generador, fuente, Bode, entradas y salidas digitales y calibración |
| [CamiLab](./CamiLab) | Editor visual de bloques con panel frontal y diagrama, con 9 ejemplos |
| Flasher, Probe y Tester | Cargar el firmware y probar la placa |

El Hub y CamiLab tienen un simulador, así que se pueden probar sin placa. Solo se han verificado con la ESP32 Wrover. Más detalles en [Herramientas de escritorio](./Herramientas).

## Instalación

Necesitas **LabVIEW 2025 Q1 o superior**, **NI-VISA** y **VI Package Manager (VIPM)**.

- [Descargar LabVIEW](https://www.ni.com/es/support/downloads/software-products/download.labview.html)
- [Descargar JKI VI Package Manager](https://www.ni.com/es/support/downloads/tools-network/download.jki-vi-package-manager.html)

### Instalación en línea

1. Abre VIPM y selecciona tu versión de LabVIEW.
2. Busca **LV_ESP32**, abre el paquete y presiona **Install**.
3. Abre uno de los ejemplos para comprobar que quedó instalado.

### Instalación local

1. Descarga el paquete `.vip` desde la sección **Releases** del repositorio de GitHub.
2. En VIPM: **File, Open Package File(s)** y elige el archivo descargado.
3. Presiona **Add To Library & Install**.
4. Abre uno de los ejemplos para comprobar que quedó instalado.

El paquete incluye los **firmwares ya compilados** (`firmware\bin`), las herramientas de carga (esptool, dfu-util y avrdude, en `Config\flashtools`), el **programa de carga con ventana** (`scripts\Flasher.bat`), las herramientas de escritorio ([Hub y CamiLab](./Herramientas)) y los VIs (`Basicas`, `Avanzadas`, `Interno` y `Ejemplos`). No hay que instalar Arduino IDE ni PlatformIO, ni compilar nada. Las herramientas de escritorio necesitan internet solo la primera vez, para instalar PyQt5.

También puedes descargar el repositorio como ZIP; si lo haces, desbloquéalo antes de extraerlo (ver [Los archivos .bat no se ejecutan](./FAQ#los-archivos-bat-no-se-ejecutan)).

## Primeros pasos

1. Conecta la placa por USB con un cable **de datos**, no solo de carga.
2. Abre `scripts\Flasher.bat` con doble clic y elige **Cargar firmware**.
3. Elige la placa y el puerto, y presiona **Cargar firmware**.
4. Abre un ejemplo en LabVIEW (por ejemplo `Ejemplos\Basicos\Digital_Write_Ex.vi`), elige el recurso VISA de tu placa y ejecútalo.

Los pasos completos están en [Configuración de Hardware](./Configuración-de-Hardware).

## Documentación

| Página | Contenido |
|---|---|
| [Hardware compatible](./Hardware_compatible) | Placas, canales, pines y limitaciones |
| [Configuración de Hardware](./Configuración-de-Hardware) | Cargar el firmware y probar la placa |
| [Comunicación LabVIEW y placa](./Comunicación-LabVIEW-ESP32) | El protocolo serie, comando por comando |
| [Herramientas de escritorio](./Herramientas) | Hub, CamiLab, Flasher, Probe y Tester, cómo abrirlas y sus límites |
| [Hub](./Hub) | Instrumentos virtuales y calibración |
| [CamiLab](./CamiLab) | Editor visual de bloques y ejemplos |
| [Funciones Disponibles](./Funciones-Disponibles) | Los VIs del proyecto y lo que hace cada uno |
| [Ejemplos](./Ejemplos) | Ejemplos básicos y avanzados |
| [Preguntas Frecuentes (FAQ)](./FAQ) | Dudas y solución de problemas |

## Autoría

- **Pablo José López Mazariegos**: diseño, desarrollo y programación principal en LabVIEW y firmware. Tesla Lab, Universidad Galileo.
- **Ing. Amílcar Veliz**: colaboración en la documentación técnica y en el diseño de los diagramas en LabVIEW.
- **Universidad Galileo**: apoyo académico y recursos para la realización de este framework.

## Licencia

Distribuido bajo la licencia **MIT**: se puede usar, modificar y distribuir con fines educativos, personales o comerciales, manteniendo el crédito a los autores originales.
