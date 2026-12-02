# Personalización con JSON

[English](./Personalization)

Hay tres archivos JSON que puedes editar con cualquier editor de texto para ajustar el proyecto a tu gusto.

| Archivo | Para qué sirve |
|---|---|
| `~\.lv_hub.json` | Idioma, tema y colores |
| `~\.cal_mod.json` | Calibración de cada placa |
| `~\MiLOVIP\bloques\*.json` | Bloques propios de MiLOVIP |

Cierra la herramienta antes de editar y guarda una copia por si algo sale mal. Si el JSON queda roto (una coma de más, una comilla sin cerrar), la herramienta lo ignora y usa los valores por defecto.

---

## Idioma, tema y colores

**`~\.lv_hub.json`** se crea solo la primera vez que cambias el idioma o el tema desde el menú.

| Clave | Valores |
|---|---|
| `lang` | `"es"` o `"en"` |
| `theme` | `"light"`, `"dark"` o `"custom"` |
| `custom_theme` | Los colores del tema `custom` |

También puedes abrir una herramienta en inglés sin tocar el archivo con `--lang en`.

Con `"theme": "custom"` se parte del tema claro y solo cambian los colores que pongas en `custom_theme`:

| Clave | Qué colorea |
|---|---|
| `bg` | Fondo de las ventanas |
| `surface` | Paneles y tarjetas |
| `text` | Texto principal |
| `text2` | Texto secundario |
| `accent` | Selecciones y enlaces |
| `screen` | Fondo de las gráficas |
| `signal` | Curva de las gráficas |
| `alert` | Errores y avisos |

Los valores van en hexadecimal (`"#rrggbb"`). Las claves que no estén en la lista se ignoran.

Un tema oscuro con acento naranja:

```json
{
  "lang": "es",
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

## Calibración de la placa

**`~\.cal_mod.json`** lo escribe el TLG Instrument Manager cuando calibras una placa, así que normalmente no hace falta crearlo. Corrige las lecturas del ADC y el Vref de esa placa en particular.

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

| Clave | Qué es |
|---|---|
| `boards` | Una entrada por tipo de placa (`ESP32`, `UNO`...) |
| `vref` | Vref medido, de 1 a 6 V. Sin él se usa el nominal |
| `rref` | Resistencia de referencia para medir ohmios, de 1 Ω a 10 MΩ. Por defecto 2200 |
| `ai` | Calibración por canal analógico; la clave es el número del canal |
| `a`, `b` | Recta de corrección: voltaje = `a` × cuentas + `b` |
| `pts` | Puntos medidos al calibrar |
| `date` | Fecha de la calibración |

Lo más útil de editarlo a mano:

- **Quitar una calibración mala:** borra el canal dentro de `ai`, o el archivo entero para volver a los valores de fábrica.
- **Llevarla a otro PC:** copia el archivo.

No hace falta tocar `a` y `b`; el TLG Instrument Manager los calcula con dos puntos de medida.

---

## Bloques propios

Si necesitas mandar un comando del protocolo que MiLOVIP no trae, crea un JSON en `~\MiLOVIP\bloques\` y aparecerá en la paleta, en la categoría **Personalizados**. Cada archivo es un bloque. También puedes crearlos desde la ventana **Bloques personalizados** de MiLOVIP, sin escribir el JSON.

El nombre del archivo identifica al bloque. Si lo cambias, los instrumentos guardados que lo usan dejan de encontrarlo.

| Campo | Obligatorio | Qué es |
|---|---|---|
| `nombre` | Sí | Lo que se ve en la paleta y en el bloque |
| `cmd` | Sí | Byte del comando, de `0x00` a `0xFF` (`"0x30"` o decimal) |
| `entradas` | No | Pares `[nombre, tipo]`. El tipo es `num` (un byte, 0 a 255) o `str` (texto) |
| `respuesta` | No | Cómo se lee la respuesta de la placa. Por defecto `ack` |
| `sym` | No | Texto corto dentro del bloque |
| `doc` | No | Ayuda que se muestra al pasar el cursor |

Todos los bloques llevan además la terminal `sesión`, que marca el orden de ejecución.

| `respuesta` | La placa contesta | El bloque entrega |
|---|---|---|
| `ack` | `AA` o `XX` | `ok` (booleano) |
| `dig` | `A0` o `A1` | `valor` (booleano) |
| `int` | Un número y salto de línea | `valor` (número) |
| `line` | Texto y salto de línea | `valor` (texto) |

Los comandos de los ejemplos son inventados; usa los de tu firmware (están en `docs/Protocolo.md`).

**Un relé** (`rele.json`): manda un comando con dos números y espera confirmación.

```json
{
  "nombre": "Relé",
  "cmd": "0x30",
  "entradas": [["canal", "num"], ["estado", "num"]],
  "respuesta": "ack",
  "sym": "REL",
  "doc": "Enciende (1) o apaga (0) un relé"
}
```

**Un sensor** (`sensor_x.json`): pide un dato y recibe un entero.

```json
{
  "nombre": "Sensor X",
  "cmd": "0x31",
  "entradas": [["canal", "num"]],
  "respuesta": "int",
  "sym": "SX"
}
```

**Un mensaje** (`mensaje.json`): envía texto a un display.

```json
{
  "nombre": "Mensaje",
  "cmd": "0x32",
  "entradas": [["texto", "str"]],
  "respuesta": "ack",
  "doc": "Muestra un texto en el display"
}
```

Si un bloque no aparece, casi siempre es porque falta `nombre` o `cmd`, el `cmd` se sale de 0x00 a 0xFF, un tipo de entrada no es `num` ni `str`, o el JSON está mal escrito.

---

## Qué editar según lo que quieras

| Quiero... | Edito |
|---|---|
| Cambiar el idioma | `lang` en `.lv_hub.json` |
| Cambiar los colores | `custom_theme` en `.lv_hub.json` |
| Mandar un comando nuevo desde MiLOVIP | Un JSON en `~\MiLOVIP\bloques\` |
| Quitar una calibración mala | `.cal_mod.json` |

Ver también: [MiLOVIP](./MiLOVIP), [TLG Instrument Manager](./Hub) y [Comunicación](./Comunicación-LabVIEW-ESP32).
