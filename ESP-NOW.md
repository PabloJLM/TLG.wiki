# ESP-NOW

[English](./ESP-NOW-English)

ESP-NOW es comunicación inalámbrica **directa entre placas ESP32**: sin router, sin WiFi, sin configurar direcciones IP. En LV_ESP32 se usa **a través del mismo cable USB** y con el mismo protocolo serie: son tres comandos más, no una conexión nueva.

```
LabVIEW (PC 1) ── USB ── Placa A  ~~~ radio ESP-NOW ~~~  Placa B ── USB ── LabVIEW (PC 2)
```

Sirve para demostrar y practicar comunicación inalámbrica entre placas sin infraestructura de red: sensores remotos, un control remoto, difusión de un dato a varias placas.

---

## Qué necesitas

- Placas **ESP32** con la variante del firmware **"+ ESP-NOW"**: ESP32 Dev Module, WROVER o Arduino Nano ESP32. Las placas Arduino AVR (UNO, Nano, MEGA) no tienen radio.
- Al menos **dos** placas con esa variante cargada. Cárgala desde [Cargar firmware](./Configuración-de-Hardware), eligiendo la placa que dice "+ ESP-NOW".
- Las dos placas en el **mismo canal** (por defecto lo están, porque llevan el mismo firmware).

La variante "+ ESP-NOW" mantiene todo lo demás: sigue funcionando igual desde los VIs normales por USB.

---

## Cómo se usa

### 1. Conocer la MAC de cada placa

Cada placa tiene una dirección MAC única. La obtienes con el comando de **identidad** (`0xEF`):

```
envía:    EF
responde: LV,ESP32-ESPNOW,2.1.0,AA:BB:CC:DD:EE:FF
```

El último campo es la MAC. Anótala: es la "dirección" a la que le envías los mensajes.

### 2. Enviar (`0xD1`)

```
D1 [mac0..mac5] [largo] [datos…]
```

Hasta **200 bytes** por mensaje. Responde `AA` si el envío fue aceptado y `XX` si falló o el mensaje es demasiado largo. La primera vez que envías a una MAC, el firmware la registra solo.

`AA` confirma que el mensaje se entregó al radio; no demuestra que la otra placa lo recibió. Si necesitas certeza, haz que el receptor conteste.

**Difusión (broadcast):** para enviar a **todas** las placas a la vez usa la MAC `FF:FF:FF:FF:FF:FF`. No hay un comando aparte.

### 3. Recibir (`0xD2`)

Es una **consulta**, no una suscripción: la preguntas y la placa contesta de inmediato.

```
envía:    D2
responde: AA:BB:CC:DD:EE:FF,hola     (hay un mensaje: MAC de origen, coma y los datos)
          -                           (no hay nada)
```

Nunca bloquea. Desde LabVIEW la usas en un **loop** que pregunta cada 20 a 100 ms. La cola guarda hasta **6 mensajes**; si llegan más rápido de lo que los consultas, se pueden perder mensajes.

Si un mensaje trae saltos de línea en su contenido, el firmware los cambia por espacios para que cada mensaje sea una sola línea.

### 4. Cambiar de canal (`0xD3`)

```
D3 [canal]        canal: 1 a 13
```

Dos placas solo se ven si están en el mismo canal. Cámbialo solo si hay interferencia o si quieres **separar grupos** de placas en el mismo salón.

---

## En LabVIEW

El paquete todavía no incluye VIs de ESP-NOW. Se arman con los mismos bloques de siempre: dos VIs pequeños, **Enviar** y **Recibir**, que escriben los bytes del comando por VISA y leen la respuesta.

- **Enviar:** MAC (6 bytes), texto → escribe `D1`, MAC, largo y datos; lee 2 bytes (`AA`/`XX`).
- **Recibir:** escribe `D2`; lee una línea. Si es `-`, no hay mensaje; si no, sepárala en la primera coma: antes, la MAC de origen; después, los datos.

Puedes ver la secuencia de bytes exacta con `Protocol Debug.vi` (ver [Ejemplos](./Ejemplos)).

---

## Probarlo sin LabVIEW

**Probar tarjeta** puede comprobar ESP-NOW entre dos placas: en el campo **Segunda placa** pon el puerto de la otra placa y presiona **Probar**. Ver [Configuración de Hardware](./Configuración-de-Hardware#paso-5-probar-la-tarjeta).

---

## Limitaciones

- **ADC2 no se puede leer con el radio encendido.** Los pines GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26 y 27 devuelven `-1`. Usa pines del ADC1 (GPIO 32 a 39).
- Es comunicación **entre placas**: no llega a internet ni a un celular.
- La placa **no mantiene** mensajes sin consultar más allá de la cola de 6.
- No hay WiFi ni MQTT en esta versión; ESP-NOW es la vía inalámbrica del framework. Ver [FAQ](./FAQ).
