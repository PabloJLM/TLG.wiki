# ESP-NOW

[Español](./ESP-NOW)

ESP-NOW is **direct wireless communication between ESP32 boards**: no router, no WiFi, no IP addresses to configure. In LV_ESP32 it is used **through the same USB cable** and with the same serial protocol: it is three more commands, not a new connection.

```
LabVIEW (PC 1) ── USB ── Board A  ~~~ ESP-NOW radio ~~~  Board B ── USB ── LabVIEW (PC 2)
```

It is useful to demonstrate and practice wireless communication between boards with no network infrastructure: remote sensors, a remote control, broadcasting a value to several boards.

---

## What you need

- **ESP32** boards with the **"+ ESP-NOW"** firmware variant: ESP32 Dev Module, WROVER or Arduino Nano ESP32. Arduino AVR boards (UNO, Nano, MEGA) have no radio.
- At least **two** boards with that variant loaded. Load it from [Upload firmware](./Hardware_Configuration), choosing the board that says "+ ESP-NOW".
- Both boards on the **same channel** (they are by default, since they run the same firmware).

The "+ ESP-NOW" variant keeps everything else: it still works the same from the normal VIs over USB.

---

## How to use it

### 1. Find each board's MAC

Every board has a unique MAC address. You get it with the **identity** command (`0xEF`):

```
send:  EF
reply: LV,ESP32-ESPNOW,2.1.0,AA:BB:CC:DD:EE:FF
```

The last field is the MAC. Write it down: it is the "address" you send messages to.

### 2. Send (`0xD1`)

```
D1 [mac0..mac5] [length] [data…]
```

Up to **200 bytes** per message. It answers `AA` if the send was accepted and `XX` if it failed or the message is too long. The first time you send to a MAC, the firmware registers it by itself.

`AA` confirms the message was handed to the radio; it does not prove the other board received it. If you need certainty, have the receiver answer.

**Broadcast:** to send to **all** boards at once use the MAC `FF:FF:FF:FF:FF:FF`. There is no separate command.

### 3. Receive (`0xD2`)

It is a **poll**, not a subscription: you ask and the board answers immediately.

```
send:  D2
reply: AA:BB:CC:DD:EE:FF,hello     (a message: source MAC, a comma and the data)
       -                            (nothing waiting)
```

It never blocks. From LabVIEW you use it in a **loop** that polls every 20 to 100 ms. The queue holds up to **6 messages**; if they arrive faster than you poll, messages can be lost.

If a message contains line breaks, the firmware replaces them with spaces so each message is a single line.

### 4. Change channel (`0xD3`)

```
D3 [channel]        channel: 1 to 13
```

Two boards only see each other on the same channel. Change it only if there is interference or if you want to **separate groups** of boards in the same room.

---

## In LabVIEW

The package does not include ESP-NOW VIs yet. They are built from the usual blocks: two small VIs, **Send** and **Receive**, that write the command bytes over VISA and read the reply.

- **Send:** MAC (6 bytes), text → writes `D1`, MAC, length and data; reads 2 bytes (`AA`/`XX`).
- **Receive:** writes `D2`; reads one line. If it is `-`, there is no message; otherwise split it at the first comma: before it, the source MAC; after it, the data.

You can see the exact byte sequence with `Protocol Debug.vi` (see [Examples](./Examples)).

---

## Test it without LabVIEW

**Probar** (Test board) can check ESP-NOW between two boards: in the **Segunda placa** (Second board) field enter the other board's port and click **Probar**. See [Hardware Configuration](./Hardware_Configuration#step-5-test-the-board).

---

## Limitations

- **ADC2 cannot be read with the radio on.** Pins GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26 and 27 return `-1`. Use ADC1 pins (GPIO 32 to 39).
- It is communication **between boards**: it does not reach the internet or a phone.
- The board **does not keep** unpolled messages beyond the queue of 6.
- There is no WiFi or MQTT in this version; ESP-NOW is the framework's wireless path. See the [FAQ](./FAQ_English).
