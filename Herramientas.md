# Herramientas de escritorio

[English](./Tools)

Además de los VIs de LabVIEW, el proyecto trae herramientas en Python que hablan con la placa por el mismo protocolo serie. Sirven para cargar el firmware, probar la placa y usar la placa sin LabVIEW.

Los nombres **Hub** y **CamiLab** son provisionales y pueden cambiar.

| Herramienta | Para qué sirve | Se abre con |
|---|---|---|
| [Hub](./Hub) | Instrumentos virtuales (multímetro, osciloscopio, generador, fuente, Bode, entradas y salidas digitales y calibración) | `scripts\Hub.bat` |
| [CamiLab](./CamiLab) | Editor visual de bloques con panel frontal y diagrama, parecido a LabVIEW | `scripts\CamiLab.bat` |
| Flasher | Carga el firmware en la placa | `scripts\Flasher.bat` |
| Probe | Prueba el protocolo contra la placa y dice qué comandos responden | `scripts\Probe.bat` |
| Tester | Ventana para mandar comandos sueltos y ver la respuesta en hexadecimal | `scripts\Tester.bat` |

## Cómo abrirlas

**Windows.** Doble clic en el `.bat` de la tabla. El proyecto trae su propio Python en `Config\python`. La primera vez se instala PyQt5 dentro del proyecto, necesita internet y pesa unos 60 MB.

**Linux y macOS.** Usa `scripts/lv.sh` con el nombre de la herramienta.

```
scripts/lv.sh hub
scripts/lv.sh camilab
scripts/lv.sh flasher
scripts/lv.sh tester
scripts/lv.sh probe
```

La primera vez crea un entorno en `.venv` con PyQt5 y pyserial. Necesita `python3` y `python3-venv`.

## Idioma y simulador

- Hub y CamiLab están en español e inglés. Se cambia desde la propia ventana.
- El Hub acepta `--port COM5` para conectar directo, `--sim` para usar el simulador, `--lang en` para el idioma y `--tool dmm` para abrir un instrumento al conectar.
- El **simulador** es una placa virtual que responde el mismo protocolo. Sirve para probar los instrumentos, los ejemplos de CamiLab y las clases sin tener la placa. En el Hub aparece en la lista de puertos como Simulador. Un instrumento medido en el simulador no demuestra nada sobre la placa real.

## Flasher

`Flasher.bat` abre una ventana con dos botones.

- **Cargar firmware** es el que se usa en [Configuración de Hardware](./Configuración-de-Hardware). Elige la placa y el puerto, y carga el firmware con esptool, dfu-util o avrdude según la placa. Al terminar manda un ping.
- **WiFi y FTP** solo sirve con el firmware ONLINE. Guarda la red WiFi en la placa, la conecta y enciende el FTP para ver la tarjeta SD desde la computadora.

## Probe y Tester

- **Probe** corre una secuencia de pruebas contra la placa. Comprueba la identidad, rechaza canales inexistentes, prueba salidas, lecturas y NeoPixel, y marca cada comando como correcto o fallido.
- **Tester** manda un comando a la vez. Hay un campo por parámetro, un historial con las flechas y la respuesta en hexadecimal y en texto. Con el firmware ONLINE agrega botones para WiFi y FTP.

Sirven para saber si un problema viene de la placa o del VI de LabVIEW.

## Estado y límites

Estas herramientas son recientes.

- Solo se han verificado con una placa real, la **ESP32 Wrover**. Las otras placas tienen firmware y pines definidos, pero no hay pruebas en hardware.
- Los límites que muestra el Hub salen del diseño y no están caracterizados. Son de 100 a 500 lecturas analógicas por segundo en total, un osciloscopio útil hasta unos 20 a 30 Hz y un Bode hasta unos 20 Hz. El enlace es USB serie, no hay streaming.
- El generador por hardware del DAC solo existe en la ESP32 Wrover, y su tasa de 20 000 muestras por segundo está declarada y sin medir.
- La comunicación es solo serie. WiFi, FTP y SD existen como comandos del firmware ONLINE y se manejan desde el Flasher y el Tester. CamiLab tiene bloques para WiFi, FTP, diagnóstico y ping. El Hub no los usa.
