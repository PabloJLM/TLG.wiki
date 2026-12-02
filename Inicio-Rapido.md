# Inicio rápido

[English](./Quick_Start)

Esta página te lleva de la placa en la caja a tu primera lectura. Los pasos 1 a 3 son iguales para todos; en el paso 4 eliges **con LabVIEW** o **sin LabVIEW**.

## Qué necesitas

- Una placa de la lista de [Hardware compatible](./Hardware_compatible). Si dudas, la **ESP32 Wrover** es la más probada.
- Un cable USB **de datos** (los cables de solo carga no sirven).
- Windows con el proyecto ya instalado o descomprimido (ver [Instalación](./Home#instalación)).
- Para la ruta con LabVIEW: LabVIEW 2025 Q1 o superior y NI-VISA.

## Paso 1. Conecta la placa

Conecta la placa por USB. Debe aparecer como un puerto COM en el Administrador de dispositivos. Si no aparece, prueba otro cable o instala el driver de su chip ([CH340](https://sparks.gogo.co.nz/ch340.html) o [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)).

## Paso 2. Carga el firmware

1. Abre `scripts\Flasher.bat` con doble clic. La primera vez instala PyQt5 y necesita internet.
2. Elige **Cargar firmware**.
3. Elige tu **placa** y el **puerto**, y presiona **Cargar firmware**.
4. Al terminar debe aparecer la respuesta `AA` al ping.

Usa la variante **base**, salvo que necesites WiFi, FTP o SD. Detalles y problemas comunes en [Configuración de Hardware](./Configuración-de-Hardware).

Así se ve la ventana de carga:

<p align="center"><img alt="Ventana Cargar firmware" src="./imgs/herramientas/flasher_cargar.png" /></p>

## Paso 3. Revisa a qué pin va cada canal

Abre la tabla de tu placa en [Hardware compatible](./Hardware_compatible). Por ejemplo, en la ESP32 Wrover el canal 0 de salida digital es el GPIO2 y el canal 0 de entrada analógica es el GPIO36.

## Paso 4A. Con LabVIEW

1. Abre `Ejemplos\Basicos\Digital_Write_Ex.vi`.
2. En el control **recurso VISA** elige el puerto de tu placa.
3. Pon el canal en 0 y ejecuta el VI. Cambia el interruptor y la salida debe cambiar de estado (conecta un LED con su resistencia para verlo).
4. Termina siempre con el botón **Stop**, no con el de abortar, para que se libere el puerto.

Para seguir: [Ejemplos](./Ejemplos) y [Funciones Disponibles](./Funciones-Disponibles).

## Paso 4B. Sin LabVIEW

1. Abre `scripts\Hub.bat` con doble clic.
2. Elige el puerto y presiona **Conectar**. Espera unos 2 segundos, porque la placa se reinicia.
3. Abre el instrumento **DMM** para medir una entrada analógica, o **DigOut** para encender una salida.

Si prefieres armar tu propio instrumento con bloques, abre `scripts\MiLOVIP.bat` y carga un ejemplo desde **Archivo, Ejemplos**.

**Sin placa:** en la lista de puertos elige **Simulador**. Sirve para aprender la interfaz, pero lo que mides ahí no dice nada de la placa real.

Para seguir: [TLG Instrument Manager](./Hub) y [MiLOVIP](./MiLOVIP).

## Si algo no funciona

| Síntoma | Qué hacer |
|---|---|
| No aparece el puerto | Otro cable (de datos), otro puerto USB o instalar el driver |
| Falla la carga | Cierra todo lo que use el puerto. En algunas ESP32, mantén presionado BOOT al empezar |
| El `.bat` se abre y se cierra | Ver [Los archivos .bat no se ejecutan](./FAQ#los-archivos-bat-no-se-ejecutan) |
| El VI da timeout | Revisa el puerto, que el firmware esté cargado y que nada más use el puerto |
| La placa responde `XX` | Canal fuera de rango o función que esa placa no tiene (por ejemplo, DAC en un Uno) |

Más soluciones en la [FAQ](./FAQ).
