# Wiki de TLG

Español | [English](./Home-English)

<div align="center">
  <img width="800" alt="Universidad Galileo" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />
</div>

## Qué es TLG

TLG es un framework educativo de código abierto para **usar una placa ESP32, Arduino o Nucleo como tarjeta de adquisición de datos** conectada por USB. Tú no programas la placa: cargas un firmware ya compilado y la controlas desde la computadora.

Se puede controlar de dos maneras:

- **Con LabVIEW**, usando los VIs y ejemplos del proyecto.
- **Sin LabVIEW**, usando dos programas de escritorio en Python: el **TLG Instrument Manager** (instrumentos virtuales) y **MiLOVIP** (editor visual de bloques).

Lo difícil (firmware, protocolo, herramientas de carga) viene resuelto, y el estudiante se concentra en aprender instrumentación virtual.

```
Computadora (LabVIEW, TLG Instrument Manager o MiLOVIP)  --  USB serie, 115200  --  placa con el firmware de TLG
```

## Por dónde empiezo

Elige la ruta que te corresponde.

| Soy... | Quiero... | Empieza aquí |
|---|---|---|
| **Estudiante con LabVIEW** | Leer sensores y mover actuadores desde un VI | [Inicio rápido](./Inicio-Rapido), después [Ejemplos](./Ejemplos) |
| **Alguien sin LabVIEW** | Medir y generar señales sin programar | [Inicio rápido](./Inicio-Rapido) (ruta sin LabVIEW), después [TLG Instrument Manager](./Hub) o [MiLOVIP](./MiLOVIP) |
| **Profesor o instructor** | Preparar el laboratorio y las placas | [Hardware compatible](./Hardware_compatible), [Configuración de Hardware](./Configuración-de-Hardware) y [Ejemplos](./Ejemplos) |
| **Desarrollador** | Mandar comandos propios o hablar con la placa desde otro programa | [Comunicación](./Comunicación-LabVIEW-ESP32) y [Personalización](./Personalizacion) |
| **Con un problema** | Resolver un error | [FAQ](./FAQ) |

## Idea clave: canales, no pines

LabVIEW (o el TLG Instrument Manager, o MiLOVIP) manda el **número de canal** (canal 0, canal 1, ...) y el firmware lo traduce al **pin físico** de cada placa. Por eso el mismo ejemplo sirve en cualquier placa: solo cambia a qué pin corresponde cada canal. La tabla de cada placa está en [Hardware compatible](./Hardware_compatible).

## Placas soportadas

| Placa | Firmware | DAC | Verificada en hardware |
|---|---|---|---|
| ESP32 Wrover (Welcome Kit) | base y ONLINE | Sí | Sí (base) |
| Arduino Nano ESP32 | base y ONLINE | No | Sí (base) |
| Nucleo F303K8 | base | Sí | Pendiente |
| Arduino Uno | base | No | Sí |
| Arduino Nano | base | No | Sí |

"Pendiente" significa que el firmware compila y los pines están definidos, pero todavía no se ha probado con la placa real. "(base)" indica que la variante ONLINE (WiFi, FTP y SD) todavía no se ha verificado en hardware. La **variante ONLINE** agrega WiFi, servidor FTP y tarjeta SD (solo en ESP32).

## Qué se puede hacer

| Función | Detalle |
|---|---|
| Entradas y salidas digitales | Leer botones, encender LEDs |
| Entrada analógica | Cuentas del ADC en su resolución nativa: 0 a 4095 (ESP32, Nucleo) o 0 a 1023 (Uno, Nano) |
| Salida analógica (DAC) | Solo en ESP32 Wrover y Nucleo F303K8 |
| Generador de funciones | Seno, triangular, cuadrada y diente de sierra por hardware. Solo en ESP32 Wrover |
| PWM | 1 kHz, ciclo de 0 a 255 |
| Servo | De 0 a 180 grados |
| NeoPixel | Toda la tira o un píxel, hasta 16 |
| Pantalla LCD I2C | 16x2 |
| Identidad de la placa | Modelo, versión y cantidad de canales |
| WiFi, FTP y SD | Solo con el firmware ONLINE |

## Herramientas de escritorio

Programas en Python que se abren con doble clic en la carpeta `scripts`. No necesitan LabVIEW.

| Herramienta | Qué hace |
|---|---|
| [TLG Instrument Manager](./Hub) | Multímetro, osciloscopio, generador, fuente, Bode, entradas y salidas digitales, y calibración |
| [MiLOVIP](./MiLOVIP) | Editor visual de bloques con panel frontal y diagrama, parecido a LabVIEW, con 21 ejemplos |
| TLG Firmware Installer | Carga el firmware en la placa |
| TLG CLI | Manda comandos sueltos y muestra la respuesta |

El TLG Instrument Manager y MiLOVIP tienen un **simulador**: se pueden probar sin placa. Más detalles en [Herramientas de escritorio](./Herramientas).

## Instalación

Necesitas **LabVIEW 2025 Q1 o superior**, **NI-VISA** y **VI Package Manager (VIPM)**. Si solo vas a usar las herramientas de escritorio, no necesitas nada de eso.

- [Descargar LabVIEW](https://www.ni.com/es/support/downloads/software-products/download.labview.html)
- [Descargar JKI VI Package Manager](https://www.ni.com/es/support/downloads/tools-network/download.jki-vi-package-manager.html)

### Instalación en línea

1. Abre VIPM y selecciona tu versión de LabVIEW.
2. Busca **TLG**, abre el paquete y presiona **Install**.
3. Abre uno de los ejemplos para comprobar que quedó instalado.

### Instalación local

1. Descarga el paquete `.vip` desde la sección **Releases** del repositorio de GitHub.
2. En VIPM: **File, Open Package File(s)** y elige el archivo descargado.
3. Presiona **Add To Library & Install**.
4. Abre uno de los ejemplos para comprobar que quedó instalado.

### Qué incluye el paquete

| Carpeta | Contenido |
|---|---|
| `Basicas`, `Avanzadas` | VIs para usar la placa |
| `Interno` | VIs de apoyo (no se modifican) |
| `Ejemplos` | Ejemplos listos para ejecutar |
| `firmware\bin` | Firmwares ya compilados |
| `Config\flashtools` | esptool, dfu-util y avrdude |
| `Config\python` | Python propio del proyecto |
| `scripts` | Lanzadores: `Flasher.bat`, `Hub.bat`, `MiLOVIP.bat`, `Tester.bat` |
| `docs` | Protocolo y esquemas de LTspice |

No hay que instalar Arduino IDE ni PlatformIO, ni compilar nada. Las herramientas de escritorio necesitan internet solo la primera vez, para instalar PyQt5.

También puedes descargar el repositorio como ZIP. Si lo haces, desbloquéalo antes de extraerlo (ver [Los archivos .bat no se ejecutan](./FAQ#los-archivos-bat-no-se-ejecutan)).

## Todas las páginas

| Página | Contenido |
|---|---|
| [Inicio rápido](./Inicio-Rapido) | De cero a la primera lectura en 5 pasos |
| [Hardware compatible](./Hardware_compatible) | Placas, canales, pines y limitaciones |
| [Configuración de Hardware](./Configuración-de-Hardware) | Cargar el firmware y probar la placa |
| [Funciones Disponibles](./Funciones-Disponibles) | Los VIs del proyecto y lo que hace cada uno |
| [Ejemplos](./Ejemplos) | Ejemplos básicos y avanzados |
| [Herramientas de escritorio](./Herramientas) | TLG Instrument Manager, MiLOVIP, TLG Firmware Installer y TLG CLI |
| [TLG Instrument Manager](./Hub) | Instrumentos virtuales y calibración |
| [MiLOVIP](./MiLOVIP) | Editor visual de bloques |
| [Personalización](./Personalizacion) | Idioma, colores, calibración y bloques propios con JSON |
| [Comunicación](./Comunicación-LabVIEW-ESP32) | El protocolo serie, comando por comando |
| [FAQ](./FAQ) | Dudas y solución de problemas |

## Autoría

- **Pablo José López Mazariegos**: diseño, desarrollo y programación principal en LabVIEW y firmware. Tesla Lab, Universidad Galileo.
- **Ing. Amílcar Veliz**: colaboración en la documentación técnica y en el diseño de los diagramas en LabVIEW.
- **Universidad Galileo**: apoyo académico y recursos para la realización de este framework.

## Licencia

Distribuido bajo la licencia **MIT**: se puede usar, modificar y distribuir con fines educativos, personales o comerciales, manteniendo el crédito a los autores originales.
