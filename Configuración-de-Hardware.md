# Configuración de Hardware

[English](./Hardware_Configuration)

Esta página explica cómo cargar el firmware en la placa y comprobar que responde. No se necesita Arduino IDE, PlatformIO ni compilar: los firmwares ya vienen compilados en `firmware\bin`.

## Qué se necesita

- Una placa de la lista de [Hardware compatible](./Hardware_compatible).
- Un cable USB **de datos** (no solo de carga).
- Windows con el proyecto descomprimido (en Linux y macOS se usa `scripts/lv.sh`, ver [Herramientas de escritorio](./Herramientas)).
- Internet solo la primera vez que se abre el programa de carga (instala PyQt5).

Si la placa no aparece como puerto COM, instala el driver de su chip: [CH340](https://sparks.gogo.co.nz/ch340.html) o [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers).

## Cargar el firmware

1. Conecta la placa por USB.
2. Abre `scripts\Flasher.bat` con doble clic. La primera vez instala PyQt5 y puede tardar un momento. En la ventana inicial elige **Cargar firmware**.
3. En la ventana de carga, elige la **placa** y el **puerto**.
4. Presiona **Cargar firmware**. El registro muestra la salida de la herramienta de carga, igual que una terminal.
5. Al terminar, el programa envía un ping a la placa. Debe responder `AA`.

Si cierras el programa antes de que termine la carga, repítela desde el paso 3.

Así se ve la ventana de carga:

<p align="center"><img alt="Ventana Cargar firmware" src="./imgs/herramientas/flasher_cargar.png" /></p>

## Qué herramienta usa cada placa

| Placa | Herramienta | Notas |
|---|---|---|
| ESP32 Wrover (base y ONLINE) | esptool | Se graba un solo archivo en la dirección 0x0 |
| Nano ESP32 (base y ONLINE) | dfu-util | Si no entra al modo de carga, pon la placa en modo DFU (doble toque al botón RESET) |
| Nucleo F303K8 | Copia de archivo | Se copia el `.bin` a la unidad `NODE_F303K8` que aparece al conectarla |
| Arduino Uno | avrdude | 115200 baudios |
| Arduino Nano | avrdude | 57600 baudios (bootloader viejo) |

Las herramientas están en `Config\flashtools` (`esptool`, `dfu-util` y `avrdude`). El programa las usa directamente; no hay que instalarlas.

## Elegir la variante

- **Base:** funciones de entrada y salida. Úsala por defecto.
- **ONLINE:** agrega WiFi, FTP y tarjeta SD (solo ESP32). Ocupa más memoria y en ella los pines de la SD dejan de estar disponibles como DI y DO. Ver [Hardware compatible](./Hardware_compatible).

## Probar la placa

Con el firmware cargado puedes comprobar la comunicación de varias maneras:

1. **Ping desde el programa de carga:** al terminar la carga debe aparecer `AA`.
2. **Desde LabVIEW:** abre cualquiera de los ejemplos, elige el puerto en el recurso VISA y ejecútalo. Para comprobar qué firmware tiene la placa, usa el ejemplo `Ejemplos\Avanzados\Board_Info_Ex.vi`.
3. **Sin LabVIEW:** `scripts\Tester.bat` manda comandos sueltos y muestra la respuesta en hexadecimal.
4. **Con el TLG Instrument Manager:** `scripts\Hub.bat` conecta a la placa y muestra su identidad y su Vref. Ver [Herramientas de escritorio](./Herramientas).

## Si algo falla

- **No encuentra el puerto:** prueba otro cable de datos u otro puerto USB, y revisa el driver.
- **Falla la carga en un ESP32:** cierra cualquier programa que tenga el puerto abierto (monitor serie, VIs de LabVIEW). En algunas placas hay que mantener presionado el botón BOOT al empezar.
- **Nano ESP32 no se detecta:** entra al modo DFU y vuelve a cargar.
- **La placa carga pero no responde al ping:** desconecta y reconecta el USB y repite.

Más soluciones en la [FAQ](./FAQ).
