# Bienvenido a la wiki de **LV_ESP32**

Español | [English](./Home-English)

<div align="center">
  <img width="800" alt="Universidad Galileo" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

---

## ¿Qué es LV_ESP32?

LV_ESP32 es un framework educativo de código abierto que conecta **LabVIEW** con placas **ESP32** y **Arduino** por USB. Con él, un VI de LabVIEW lee y escribe pines digitales, PWM, ADC, DAC, servos, NeoPixels y pantallas LCD I2C, sin que el estudiante programe la placa.

La idea es que lo difícil (firmware, compilación, protocolo) venga resuelto, y el estudiante se concentre en aprender instrumentación virtual.

## Cómo funciona

```
LabVIEW  ──  VISA serie (USB, 115200)  ──  placa con el firmware de LV_ESP32
```

Un solo firmware y un solo protocolo para todas las placas. Los VIs son los mismos en un ESP32 que en un Arduino UNO; la capa de abstracción del firmware (`lv_hal.h`) absorbe las diferencias. Detalle en [Comunicación LabVIEW ↔ placa](./Comunicación-LabVIEW-ESP32).

## Placas soportadas

| Familia | Placas |
|---|---|
| ESP32 | Dev Module (WROOM), WROVER, ESP32-S3, Arduino Nano ESP32 |
| Arduino AVR | UNO R3, Nano, MEGA 2560 |

La lista completa, con qué se ha probado y qué no, está en [Hardware compatible](./Hardware_compatible).

## Funciones

**Básicas:** entrada y salida digital, PWM, lectura analógica (ADC) y salida analógica (DAC, donde la placa lo tiene).

**Especiales:** servo, pantalla LCD I2C, NeoPixels (todos o uno por uno), acelerómetro analógico ADXL335, generador de funciones y reportes TDMS (generar y leer).

## Instalación

Necesitas **LabVIEW 2025 Q1 o superior** y **VI Package Manager (VIPM)**.

- [Descargar LabVIEW](https://www.ni.com/es/support/downloads/software-products/download.labview.html)
- [Descargar JKI VI Package Manager](https://www.ni.com/es/support/downloads/tools-network/download.jki-vi-package-manager.html)

### Instalación en línea

1. Abre VIPM y selecciona tu versión de LabVIEW.
2. Busca **LV_ESP32**, abre el paquete y presiona **Install**.
3. Abre uno de los ejemplos para comprobar que quedó instalado.

### Instalación local

1. Descarga el paquete `.vip` desde el repositorio de GitHub.
2. En VIPM: **File → Open Package File(s)** y elige el archivo descargado.
3. Presiona **Add To Library & Install**.
4. Abre uno de los ejemplos para comprobar que quedó instalado.

## Dos formas de obtener el proyecto

| | Repositorio o paquete `.vip` | ZIP portable |
|---|---|---|
| Qué es | Las fuentes del proyecto | Una carpeta ya armada: `LV_ESP32_Portable_<fecha>.zip` |
| Peso | Liviano | Pesado (trae el soporte de las placas dentro) |
| Internet | Una vez, para **Instalar dependencias** (~1 GB en ESP32) | **No hace falta**: todo viene adentro |
| Ideal para | Quien desarrolla o quiere la última versión | Clases y laboratorios con red limitada |

El **ZIP portable** trae Python con PyQt5, arduino-cli, el soporte de las familias de placas con las que se armó (ESP32 y/o Arduino AVR), las librerías y el firmware. Se descomprime y se usa, sin instalar nada. Si usas una placa de una familia que no se incluyó, hay que correr **Instalar dependencias** una vez, con internet.

Quien prepara el ZIP corre `tools\make_bundle.py` en su computadora (ya con las dependencias instaladas) y lo reparte. Si descargaste un ZIP, **desbloquéalo antes de extraerlo** (ver [Los archivos .bat no se ejecutan](./FAQ#los-archivos-bat-no-se-ejecutan)).

## Primeros pasos (5 minutos)

1. Conecta la placa por USB (con un cable **de datos**, no solo de carga).
2. En la carpeta del paquete abre `tools\lv_gui.bat` con doble clic.
3. Presiona **Instalar dependencias** (una sola vez, necesita internet; con el ZIP portable ya no hace falta).
4. Presiona **Cargar firmware**, elige tu placa y el puerto, y carga.
5. Abre un ejemplo en LabVIEW, elige el recurso VISA de tu placa y ejecútalo.

Los pasos con capturas y qué hacer si algo falla están en [Configuración de Hardware](./Configuración-de-Hardware).

## Documentación

| Página | Contenido |
|---|---|
| [Hardware compatible](./Hardware_compatible) | Placas, pines y limitaciones de cada una |
| [Configuración de Hardware](./Configuración-de-Hardware) | Instalar dependencias, cargar firmware y probar la tarjeta |
| [Comunicación LabVIEW ↔ placa](./Comunicación-LabVIEW-ESP32) | El protocolo serie, comando por comando |
| [Funciones Disponibles](./Funciones-Disponibles) | Los VIs del paquete y lo que hace cada uno |
| [Ejemplos](./Ejemplos) | Ejemplos básicos y avanzados |
| [Preguntas Frecuentes (FAQ)](./FAQ) | Dudas y solución de problemas |

## Autoría

- **Pablo José López Mazariegos** — diseño, desarrollo y programación principal en LabVIEW y firmware. Tesla Lab, Universidad Galileo.
- **Ing. Amílcar Veliz** — colaboración en la documentación técnica y en el diseño de los diagramas en LabVIEW.
- **Universidad Galileo** — apoyo académico y recursos para la realización de este framework.

## Licencia

Distribuido bajo la licencia **MIT**: se puede usar, modificar y distribuir con fines educativos, personales o comerciales, manteniendo el crédito a los autores originales.
