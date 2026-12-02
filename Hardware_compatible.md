# Hardware compatible

[English](./Compatible_hardware)

TLG usa **canales**: LabVIEW manda el número de canal y cada placa lo traduce a un pin físico fijo. Un canal fuera de rango responde error (`XX`; en analógico, `-2`). La referencia completa también está en `firmware\PINOUT.md` del proyecto.

## Placas y firmwares

| Placa | Firmware (archivo en `firmware\bin`) | Carga |
|---|---|---|
| ESP32 Wrover (Welcome Kit) | `esp32_wrover.bin` | USB, esptool |
| ESP32 Wrover con WiFi/FTP/SD | `esp32_wrover_online.bin` | USB, esptool |
| Arduino Nano ESP32 | `nano_esp32.bin` | USB, dfu-util |
| Arduino Nano ESP32 con WiFi/FTP/SD | `nano_esp32_online.bin` | USB, dfu-util |
| Nucleo F303K8 | `nucleo_f303k8.bin` | copia a la unidad NODE_F303K8 |
| Arduino Uno | `uno.hex` | USB, avrdude |
| Arduino Nano (ATmega328P) | `nano.hex` | USB, avrdude |

Todos los firmwares compilan. Están verificados en hardware el ESP32 Wrover, el Nano ESP32, el Uno y el Nano, en su variante base. Faltan la Nucleo F303K8 y las variantes ONLINE (WiFi, FTP y SD).

## Capacidades por placa

| Placa | DI | DO | AI | AO (DAC) | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| ESP32 Wrover | 10 | 3 | 6 | 1 | 2 | 2 | 2 |
| Nano ESP32 | 10 | 3 | 6 | 0 | 3 | 2 | 2 |
| Uno | 7 | 2 | 4 | 0 | 3 | 2 | 2 |
| Nano | 7 | 2 | 6 | 0 | 3 | 2 | 2 |
| Nucleo F303K8 | 6 | 1 | 4 | 1 | 3 | 2 | 2 |

En las variantes ONLINE, algunos canales DI y DO desaparecen porque sus pines pasan a usarse para la tarjeta SD. Los demás números de canal no cambian. Cada placa informa sus cantidades con el comando de identidad (`0xEF`), que usa el ejemplo `Board_Info_Ex`.

## Pinout por placa

Los números de canal son los que manda LabVIEW. Marcas usadas en las tablas:

- `*`: ese canal DI comparte pin con una entrada analógica, así que el pin se puede leer como digital o como analógico (el modo cambia solo en cada lectura).
- `(base)`: solo existe en la variante base. En las variantes ONLINE esos pines pasan a ser la tarjeta SD y DI y DO terminan antes; los demás números de canal no cambian.
- `(ADC2)`: devuelve `-1` mientras el WiFi esté conectado (variantes ONLINE).
- `(defecto)`: pin de la tira NeoPixel al arrancar; se cambia con el comando `0A`.

### ESP32 Wrover (Welcome Kit)

<p align="center">
  <img alt="Pinout de ESP32 Wrover" src="./imgs/tlg_pinout_esp32_wrover.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | GPIO0 | GPIO2 | GPIO36 | GPIO26 (DAC1) | GPIO4 | GPIO13 | GPIO25 (defecto) |
| 1 | GPIO15 | GPIO19 (base) | GPIO39 |  | GPIO12 | GPIO14 | GPIO27 |
| 2 | GPIO36 * | GPIO23 (base) | GPIO34 |  |  |  |  |
| 3 | GPIO39 * |  | GPIO35 |  |  |  |  |
| 4 | GPIO34 * |  | GPIO32 |  |  |  |  |
| 5 | GPIO35 * |  | GPIO33 |  |  |  |  |
| 6 | GPIO32 * |  |  |  |  |  |  |
| 7 | GPIO33 * |  |  |  |  |  |  |
| 8 | GPIO5 (base) |  |  |  |  |  |  |
| 9 | GPIO18 (base) |  |  |  |  |  |  |

- LCD I2C: SDA = GPIO21, SCL = GPIO22.
- SD (solo ONLINE): SCK = GPIO18, MISO = GPIO19, MOSI = GPIO23, CS = GPIO5.
- Todas las entradas analógicas son ADC1: funcionan aunque el WiFi esté encendido.
- GPIO12 es pin de arranque: la carga conectada debe estar en bajo al encender. GPIO0 a tierra al encender activa el modo de carga.
- No están disponibles en esta placa: GPIO16 y 17 (PSRAM), GPIO6 a 11 (flash).


### Arduino Nano ESP32

<p align="center">
  <img alt="Pinout de Arduino Nano ESP32" src="./imgs/tlg_pinout_nano_esp32.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | D0 | D9 | A0 |  | D4 | D7 | D2 (defecto) |
| 1 | D1 | D12 (base) | A1 |  | D5 | D8 | D3 |
| 2 | A0 * | D13 (base) | A2 |  | D6 |  |  |
| 3 | A1 * |  | A3 |  |  |  |  |
| 4 | A2 * |  | A6 (ADC2) |  |  |  |  |
| 5 | A3 * |  | A7 (ADC2) |  |  |  |  |
| 6 | A6 * (ADC2) |  |  |  |  |  |  |
| 7 | A7 * (ADC2) |  |  |  |  |  |  |
| 8 | D10 (base) |  |  |  |  |  |  |
| 9 | D11 (base) |  |  |  |  |  |  |

- LCD I2C: A4 (SDA), A5 (SCL).
- SD (solo ONLINE): SCK = D13, MISO = D12, MOSI = D11, CS = D10.
- Sin DAC: la salida analógica responde `XX`.


### Arduino Uno

<p align="center">
  <img alt="Pinout de Arduino Uno" src="./imgs/tlg_pinout_uno.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | D2 | D12 | A0 |  | D3 | D9 | D6 (defecto) |
| 1 | D4 | D13 | A1 |  | D5 | D10 | D8 |
| 2 | D7 |  | A2 |  | D11 |  |  |
| 3 | A0 * |  | A3 |  |  |  |  |
| 4 | A1 * |  |  |  |  |  |  |
| 5 | A2 * |  |  |  |  |  |  |
| 6 | A3 * |  |  |  |  |  |  |

- LCD I2C: A4 (SDA), A5 (SCL). D0 y D1 son el USB.
- La entrada analógica es de 10 bits y devuelve cuentas de 0 a 1023, sin escalar.
- El servo usa el Timer1, por eso D9 y D10 son solo servo y no se ofrecen como PWM.
- Mientras se actualiza la tira NeoPixel se desactivan las interrupciones y el servo puede temblar un instante.


### Arduino Nano (ATmega328P)

<p align="center">
  <img alt="Pinout de Arduino Nano" src="./imgs/tlg_pinout_nano.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | D2 | D12 | A0 |  | D3 | D9 | D6 (defecto) |
| 1 | D4 | D13 | A1 |  | D5 | D10 | D8 |
| 2 | D7 |  | A2 |  | D11 |  |  |
| 3 | A0 * |  | A3 |  |  |  |  |
| 4 | A1 * |  | A6 |  |  |  |  |
| 5 | A2 * |  | A7 |  |  |  |  |
| 6 | A3 * |  |  |  |  |  |  |

Igual que el Uno, con dos entradas analógicas más (A6 y A7). Esos dos pines son solo analógicos: no están en la lista DI.


### Nucleo F303K8

<p align="center">
  <img alt="Pinout de Nucleo F303K8" src="./imgs/tlg_pinout_nucleo_f303k8.png" />
</p>

| Canal | DI | DO | AI | AO | PWM | Servo | NeoPixel |
|---|---|---|---|---|---|---|---|
| 0 | PA10 (D0) | PB3 (D13, LED) | PA0 (A0) | PA4 (A3, DAC1) | PA8 (D9) | PB5 (D11) | PB0 (D3) (defecto) |
| 1 | PA9 (D1) |  | PA1 (A1) |  | PA11 (D10) | PB4 (D12) | PA12 (D2) |
| 2 | PA0 * |  | PA3 (A2) |  | PB1 (D6) |  |  |
| 3 | PA1 * |  | PA7 (A6) |  |  |  |  |
| 4 | PA3 * |  |  |  |  |  |  |
| 5 | PA7 * |  |  |  |  |  |  |

- LCD I2C: PB7 (SDA, D4), PB6 (SCL, D5).
- Reservados: PA2 y PA15 (puerto serie USB del ST-Link, que es el puerto del protocolo), PA13 y PA14 (SWD), PA5 y PA6 (unidos a PB7 y PB6 por puentes de la placa), PF0 y PF1 (reloj del ST-Link).


## Notas por placa

- **Entrada analógica:** devuelve las cuentas del ADC en su resolución nativa, sin escalar: 0 a 4095 en ESP32, Nano ESP32 y Nucleo (12 bits) y 0 a 1023 en Uno y Nano (10 bits). Para pasar a voltios divide entre el máximo de la placa (4095 o 1023) y multiplica por Vref.
- **Salida analógica (DAC):** solo el ESP32 clásico y la Nucleo F303K8 tienen DAC real. En las demás placas el comando responde `XX`.
- **ADC2 y WiFi:** en las variantes ONLINE, los pines ADC2 devuelven `-1` mientras el WiFi está conectado. En el ESP32 Wrover todas las entradas analógicas son ADC1, así que no se ven afectadas.
- **Pines de arranque del ESP32:** GPIO0, 2, 12 y 15 afectan el arranque. No conectes cargas que los fuercen a un nivel al encender (GPIO12 en el PWM canal 1, por ejemplo).
- **LCD I2C:** ESP32 Wrover usa SDA = GPIO21 y SCL = GPIO22. Nano ESP32, Uno y Nano usan A4 (SDA) y A5 (SCL). Nucleo F303K8 usa PB7 (SDA) y PB6 (SCL).
- **NeoPixel:** hasta 16 pixeles. El pin por defecto es el canal 0 de la tabla NeoPixel; se puede cambiar con el comando `0x0A`.
- **Uno y Nano:** tienen solo 2 KB de RAM y el servo ocupa el Timer1, por eso D9 y D10 son solo servo.
- **Nano ESP32:** el firmware se compila con la numeración por GPIO, pero los nombres D2, A0, etc. siguen siendo los de la placa.

## Placas no soportadas

ESP32-C3, ESP32-C6, ESP32-S3 genéricas, ESP32 WROOM genéricas y Arduino MEGA no tienen firmware preparado en esta versión.
