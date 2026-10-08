# Hardware compatible

[English](./Compatible_hardware)

LV_ESP32 usa **un solo firmware** (`firmware/firmware.ino`) que se compila con **arduino-cli** para cada placa. Lo que cambia entre placas está aislado en `lv_hal.h`, así que los VIs no cambian al cambiar de placa.

---

## Catálogo de placas

| Placa | Estado | Notas |
|---|---|---|
| ESP32 Dev Module (WROOM) | En catálogo | Placa base del catálogo. Con el firmware anterior (v2) funcionaba completa, incluido el DAC. |
| ESP32 WROVER | Probada | Todo funciona, incluido el DAC. Placa principal de las demos. |
| Arduino UNO R3 | Probada | Sin DAC. ADC escalado a 12 bits por el firmware. |
| Arduino Nano | En catálogo | Sin DAC. Usa la configuración de bootloader viejo (`atmega328old`). |
| ESP32-S3 Dev Module | En catálogo | Sin DAC. |
| Arduino Nano ESP32 | En catálogo | Placa oficial de Arduino (ESP32-S3). Sin DAC. NeoPixel en otro pin. |
| Arduino MEGA 2560 | En catálogo | Sin DAC. |
| ESP32 / WROVER / Nano ESP32 **+ ESP-NOW** | En catálogo | Mismo firmware con radio activado. Ver [ESP-NOW](./ESP-NOW). |

**Probada** significa que se cargó el firmware actual y se corrió **Probar tarjeta** contra el hardware real. **En catálogo** significa que la placa está configurada y debería funcionar, pero no se ha verificado en hardware todavía; si la usas y funciona (o falla), avísanos.

### No soportadas por ahora

- **ESP32-C3 y ESP32-C6**: arquitectura RISC-V, no están en el catálogo.
- **STM32**: el firmware tiene una ruta para STM32, pero nunca se ha probado en hardware.
- **Placas ESP32 con periféricos propios** (ESP32-CAM, M5Stack, TTGO…): si usan el núcleo `esp32:esp32` pueden funcionar agregándolas al catálogo (ver [FAQ](./FAQ)), pero no están validadas.

---

## Pines por defecto

Los pines que usan los ejemplos y **Probar tarjeta** son distintos en cada placa. El firmware ya resuelve los internos; tú solo eliges el pin en el VI.

| Función | ESP32 | Arduino UNO / Nano | Nano ESP32 |
|---|---|---|---|
| NeoPixel (datos) | GPIO 25 | pin 6 | D2 (GPIO 5) |
| Digital de prueba | GPIO 4 | pin 4 | D4 |
| Analógico de prueba | GPIO 34 | A0 (= 14) | A0 |
| PWM de prueba | GPIO 13 | pin 9 | D9 |
| DAC | GPIO 26 | no tiene | no tiene |

El pin del NeoPixel se puede cambiar al compilar con la bandera `-DLV_NEOPIXEL_PIN=<n>` en el catálogo de placas, sin tocar el código.

---

## Qué cambia según la placa

### ADC

El firmware **siempre devuelve 0–4095**. El ADC de un ESP32 es de 12 bits; el de un UNO es de 10 bits (0–1023) y el firmware lo escala. Así un panel calibrado para ESP32 muestra lo mismo con un UNO.

### DAC

Solo el ESP32 clásico (WROOM/WROVER) tiene DAC real, y solo en el **GPIO 26** (el 25 queda reservado al NeoPixel). En el resto de las placas el comando responde `XX` en vez de inventar un valor.

### PWM

Resolución de 8 bits (0–255) en todas. En ESP32 es PWM por hardware a 1000 Hz, con un canal propio por pin (hasta 8 pines distintos). En AVR usa `analogWrite`, que **solo funciona en los pines con `~`** (3, 5, 6, 9, 10 y 11 en el UNO) y tiene frecuencia fija de unos 490 Hz o 980 Hz según el pin.

### NeoPixel

Hasta **16 pixeles** en cadena. El orden de color es GRB (WS2812B). Si tu tira tiene menos, los índices sobrantes no iluminan nada.

### ESP-NOW y el ADC2

Con el radio encendido (variantes "+ ESP-NOW"), los pines del ADC2 del ESP32 no se pueden leer: GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26 y 27. El firmware devuelve `-1` en vez de un valor inválido. Usa pines del ADC1 (GPIO 32 a 39).

### Memoria en AVR

El UNO y el Nano tienen 2 KB de RAM. El firmware cabe, pero si añades librerías propias al sketch puede quedarse justo. Revisa la línea `Global variables use … bytes (…%)` del registro al cargar: por encima de ~75 % la placa puede reiniciarse sola.

---

## Drivers USB

Casi todas las placas se reconocen solas en Windows 10/11. Si no aparece ningún puerto, instala el driver del chip USB-serie de tu placa:

- **CH340** (muchos clones de Nano y ESP32 baratos): [descargar](https://sparks.gogo.co.nz/ch340.html)
- **CP2102** (muchas ESP32 DevKit): [descargar](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

Y usa siempre un cable USB **de datos**, no solo de carga.

---

Siguiente paso: [Configuración de Hardware](./Configuración-de-Hardware).
