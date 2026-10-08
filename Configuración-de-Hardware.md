# Configuración de Hardware

[English](./Hardware_Configuration)

Esta página lleva tu placa de "recién sacada de la caja" a "lista para usarse desde LabVIEW". Todo se hace con ventanas gráficas: **no necesitas abrir una terminal ni PowerShell**.

Son tres ventanas, con un doble clic cada una:

| Qué quieres hacer | Archivo en `tools\` | Cuándo |
|---|---|---|
| Instalar dependencias y cargar el firmware | `lv_gui.bat` | La primera vez, y cada vez que cambies de placa |
| Probar que la placa responde | `lv_probe_gui.bat` | Después de cargar el firmware, o cuando algo falla |

---

## Requisitos

- LabVIEW 2025 Q1 o superior y el paquete LV_ESP32 instalado (ver [Inicio](./Home)).
- Una placa de la lista de [Hardware compatible](./Hardware_compatible).
- Un cable USB **de datos** (no solo de carga).
- Internet **solo** la primera vez, para descargar las herramientas.

No necesitas instalar Arduino IDE, Python ni nada más: el paquete trae su propio Python y baja su propio arduino-cli, todo dentro de su carpeta. No se instala nada en tu usuario de Windows.

---

## Paso 1. Conectar la placa

Conecta la placa por USB. Windows tarda unos segundos en reconocerla la primera vez.

Si la placa no aparece más adelante en la lista de puertos, probablemente falta el driver del chip USB-serie. Ver [Drivers USB](./Hardware_compatible).

---

## Paso 2. Abrir la ventana de configuración

En la carpeta del paquete (la que contiene `Config`, `firmware` y `tools`), abre con doble clic:

```
tools\lv_gui.bat
```

Aparece una ventana con dos botones: **Instalar dependencias** y **Cargar firmware**.

Si Windows bloquea el archivo, muestra "Windows protegió su PC" o la ventana se cierra sola, mira [Los archivos .bat no se ejecutan](./FAQ#los-archivos-bat-no-se-ejecutan).

---

## Paso 3. Instalar dependencias (una sola vez)

1. Presiona **Instalar dependencias**.
2. Elige tu **placa** en la lista.
3. Presiona **Instalar dependencias** otra vez para empezar.

La ventana descarga y deja listo, dentro de la carpeta del proyecto:

| Qué | Tamaño aproximado |
|---|---|
| arduino-cli (versión fija 1.3.1, con verificación de hash) | 35 MB |
| Soporte de placas ESP32 (si elegiste una ESP32) | ~1 GB |
| Soporte de placas Arduino AVR (si elegiste UNO, Nano o MEGA) | ~200 MB |
| Librerías: Adafruit NeoPixel, ESP32Servo o Servo, LiquidCrystal I2C | pocos MB |

Tarda **de 5 a 15 minutos** con ESP32 y bastante menos con AVR. La barra de progreso y el registro avanzan en vivo. Al terminar dice que el entorno está listo para tu placa.

**Ver estado** revisa qué falta sin descargar nada. Úsalo si no estás seguro de si ya instalaste.

Cada familia se instala una vez: si luego quieres usar un UNO además de un ESP32, repite este paso eligiendo el UNO. La instalación del ESP32 no se toca.

---

## Paso 4. Cargar el firmware

1. En la ventana principal presiona **Cargar firmware**.
2. Elige tu **placa**. Si tu placa tiene variante ESP-NOW, elige la que dice "+ ESP-NOW" solo si vas a usar radio (ver [ESP-NOW](./ESP-NOW)).
3. Elige el **puerto**. Si no aparece, presiona **Actualizar**.
4. Presiona **Cargar firmware**.

El programa compila y sube el firmware. Tarda entre 30 segundos y un par de minutos, según la placa y si es la primera compilación. Al terminar, la ventana manda un PING a la placa y confirma que respondió.

**¿Cómo sé cuál es mi puerto?** En Windows aparece como `COM3`, `COM4`, etc. Si hay varios, desconecta la placa, presiona **Actualizar** y fíjate cuál desaparece.

**Cierra antes** cualquier programa que pueda tener el puerto abierto: Arduino IDE, monitores serie, y VIs de LabVIEW que estén corriendo.

Cargar el firmware es seguro de repetir. No hace falta borrar nada antes.

---

## Paso 5. Probar la tarjeta

Abre con doble clic:

```
tools\lv_probe_gui.bat
```

Es una ventana aparte, para saber en unos 30 segundos si **el problema es del firmware o del VI**.

1. Elige el **puerto** (con **Actualizar** si no aparece).
2. Revisa los pines de prueba: **digital**, **analógico** y **PWM**. Vienen con valores para ESP32 (4, 34 y 13). Si usas un Arduino UNO cámbialos por los suyos (4, 14 y 9; el analógico A0 es el 14). Ver la tabla de pines en [Hardware compatible](./Hardware_compatible).
3. **Segunda placa** es opcional y solo sirve para probar ESP-NOW entre dos placas.
4. Presiona **Probar**.

La ventana manda todos los comandos del [protocolo](./Comunicación-LabVIEW-ESP32) y verifica las respuestas. Si todo salió bien, lo dice al final. Además te pide mirar cosas físicas, porque eso un programa no lo puede verificar: que un LED a media luz se vea a media luz, que los NeoPixels pasen por rojo, verde y azul, que el DAC mida unos 2.6 V.

Resultado que **no es error**:

- En un Arduino UNO, Nano, MEGA o ESP32-S3 el comando de **DAC responde `XX`** y la prueba lo da por correcto: esas placas no tienen DAC.

Si **Probar** falla, lo más útil es copiar el registro y compartirlo al pedir ayuda (ver [FAQ](./FAQ)).

---

## Paso 6. Usar la placa desde LabVIEW

1. Abre un ejemplo del paquete (por ejemplo `Digital I_O.vi`).
2. En el control de **recurso VISA**, elige el puerto de tu placa.
3. Ejecuta el VI.

Usa siempre el selector desplegable de recurso VISA, no el nombre del COM escrito a mano: Windows puede cambiar el número cuando reconectas el USB.

Los ejemplos están explicados en [Ejemplos](./Ejemplos) y cada VI en [Funciones Disponibles](./Funciones-Disponibles).

---

## Opcional: abrir la ventana desde LabVIEW

Si prefieres no salir de LabVIEW, puedes lanzar la misma ventana con un VI propio que llame a `System Exec.vi`:

- **command line**: la ruta completa a `tools\lv_gui.bat` **entre comillas** (la ruta suele tener espacios).
- **wait until completion**: `FALSE`, para que el VI no se quede esperando.
- **working directory**: déjalo **sin cablear**. Un string vacío provoca el error 267.

Para la ventana de pruebas, igual con `tools\lv_probe_gui.bat`.

---

## Opcional: usar la consola

La interfaz gráfica es solo una cara de las mismas funciones; la consola hace lo mismo y es útil para automatizar o diagnosticar. Desde la carpeta raíz del paquete:

```
Config\python\python.exe tools\lv_setup.py doctor --board esp32_wrover
Config\python\python.exe tools\lv_setup.py boards
Config\python\python.exe tools\lv_setup.py ports
Config\python\python.exe tools\lv_setup.py deps  --board esp32_wrover
Config\python\python.exe tools\lv_setup.py flash --board esp32_wrover --port COM5
Config\python\python.exe tools\lv_probe.py --port COM5
```

`boards` lista los nombres válidos para `--board`. Los estudiantes no necesitan nada de esto.

---

## Solución de problemas

Las causas y soluciones completas están en la [FAQ](./FAQ). Las más comunes:

| Síntoma | Qué hacer |
|---|---|
| El `.bat` no abre o se cierra de inmediato | [Los archivos .bat no se ejecutan](./FAQ#los-archivos-bat-no-se-ejecutan) |
| No aparece ningún puerto | Cable de datos, otro puerto USB, driver CH340 o CP2102 |
| "Falla la carga" / "Failed to connect" | Cierra programas que usen el puerto, cambia de cable, y en algunas ESP32 mantén presionado **BOOT** al empezar la carga |
| "Falta arduino-cli" o "Falta el core" | Corre **Instalar dependencias** y déjalo terminar |
| Carga bien pero la placa no responde | Reconecta el USB y corre **Probar tarjeta** |
| Un VI tarda varios segundos en responder | Casi siempre es el **byte count** del VISA Read. Ver [FAQ](./FAQ#un-vi-tarda-varios-segundos-en-responder) |

---

Siguiente paso: [Ejemplos](./Ejemplos).
