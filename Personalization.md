# Customization with JSON

[Español](./Personalizacion)

There are three JSON files you can edit with any text editor to adjust the project to your taste.

| File | What it is for |
|---|---|
| `~\.lv_hub.json` | Language, theme and colors |
| `~\.cal_mod.json` | Calibration of each board |
| `~\MiLOVIP\bloques\*.json` | Your own MiLOVIP blocks |

Close the tool before editing and keep a copy in case something goes wrong. If the JSON is broken (an extra comma, an unclosed quote), the tool ignores it and uses the default values.

---

## Language, theme and colors

**`~\.lv_hub.json`** is created automatically the first time you change the language or the theme from the menu.

| Key | Values |
|---|---|
| `lang` | `"es"` or `"en"` |
| `theme` | `"light"`, `"dark"` or `"custom"` |
| `custom_theme` | The colors of the `custom` theme |

You can also open a tool in English without touching the file by using `--lang en`.

With `"theme": "custom"` the light theme is the starting point and only the colors you put in `custom_theme` change:

| Key | What it colors |
|---|---|
| `bg` | Window background |
| `surface` | Panels and cards |
| `text` | Main text |
| `text2` | Secondary text |
| `accent` | Selections and links |
| `screen` | Graph background |
| `signal` | Graph curve |
| `alert` | Errors and warnings |

Values are hexadecimal (`"#rrggbb"`). Keys not in the list are ignored.

A dark theme with an orange accent:

```json
{
  "lang": "en",
  "theme": "custom",
  "custom_theme": {
    "bg": "#1b1b1f",
    "surface": "#26262c",
    "text": "#ececec",
    "text2": "#9a9aa2",
    "accent": "#ff7a00",
    "screen": "#000000",
    "signal": "#00e5ff",
    "alert": "#ff5252"
  }
}
```

---

## Board calibration

**`~\.cal_mod.json`** is written by the TLG Instrument Manager when you calibrate a board, so you normally do not need to create it. It corrects the ADC readings and the Vref of that particular board.

```json
{
  "version": 1,
  "boards": {
    "ESP32": {
      "vref": 3.28,
      "rref": 2200.0,
      "ai": {
        "2": { "a": 0.000801, "b": 0.012, "pts": [], "date": "2026-11-20 18:30" }
      }
    }
  }
}
```

| Key | What it is |
|---|---|
| `boards` | One entry per board type (`ESP32`, `UNO`...) |
| `vref` | Measured Vref, from 1 to 6 V. Without it the nominal value is used |
| `rref` | Reference resistor to measure ohms, from 1 Ω to 10 MΩ. Default 2200 |
| `ai` | Calibration per analog channel; the key is the channel number |
| `a`, `b` | Correction line: voltage = `a` × counts + `b` |
| `pts` | Points measured during calibration |
| `date` | Calibration date |

The most useful things to edit by hand:

- **Remove a bad calibration:** delete the channel inside `ai`, or the whole file to go back to factory values.
- **Move it to another PC:** copy the file.

You do not need to touch `a` and `b`; the TLG Instrument Manager computes them from two measured points.

---

## Custom blocks

If you need to send a protocol command that MiLOVIP does not include, create a JSON in `~\MiLOVIP\bloques\` and it will appear in the palette, in the **Custom** category. Each file is one block. You can also create them from the **Custom blocks** window in MiLOVIP, without writing the JSON.

The file name identifies the block. If you change it, saved instruments that use it can no longer find it.

| Field | Required | What it is |
|---|---|---|
| `nombre` | Yes | What is shown in the palette and on the block |
| `cmd` | Yes | Command byte, from `0x00` to `0xFF` (`"0x30"` or decimal) |
| `entradas` | No | `[name, type]` pairs. The type is `num` (one byte, 0 to 255) or `str` (text) |
| `respuesta` | No | How the board response is read. Default `ack` |
| `sym` | No | Short text inside the block |
| `doc` | No | Help shown when you hover over the block |

Every block also has the `sesión` terminal, which sets the execution order. The field names are written in Spanish in the file, exactly as shown above.

| `respuesta` | The board answers | The block outputs |
|---|---|---|
| `ack` | `AA` or `XX` | `ok` (boolean) |
| `dig` | `A0` or `A1` | `valor` (boolean) |
| `int` | A number and a newline | `valor` (number) |
| `line` | Text and a newline | `valor` (text) |

The commands in the examples are made up; use those of your firmware (they are in [Communication](./LabVIEW-ESP32-Communication)).

**A relay** (`rele.json`): sends a command with two numbers and waits for confirmation.

```json
{
  "nombre": "Relay",
  "cmd": "0x30",
  "entradas": [["canal", "num"], ["estado", "num"]],
  "respuesta": "ack",
  "sym": "REL",
  "doc": "Turns a relay on (1) or off (0)"
}
```

**A sensor** (`sensor_x.json`): asks for a value and receives an integer.

```json
{
  "nombre": "Sensor X",
  "cmd": "0x31",
  "entradas": [["canal", "num"]],
  "respuesta": "int",
  "sym": "SX"
}
```

**A message** (`mensaje.json`): sends text to a display.

```json
{
  "nombre": "Message",
  "cmd": "0x32",
  "entradas": [["texto", "str"]],
  "respuesta": "ack",
  "doc": "Shows a text on the display"
}
```

If a block does not appear, it is almost always because `nombre` or `cmd` is missing, `cmd` is outside 0x00 to 0xFF, an input type is neither `num` nor `str`, or the JSON is malformed.

---

## What to edit depending on what you want

| I want to... | I edit |
|---|---|
| Change the language | `lang` in `.lv_hub.json` |
| Change the colors | `custom_theme` in `.lv_hub.json` |
| Send a new command from MiLOVIP | A JSON in `~\MiLOVIP\bloques\` |
| Remove a bad calibration | `.cal_mod.json` |

See also: [MiLOVIP](./MiLOVIP_English), [TLG Instrument Manager](./Hub_English) and [Communication](./LabVIEW-ESP32-Communication).
