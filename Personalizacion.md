# Personalización con archivos JSON

Varias partes del proyecto guardan su configuración en archivos JSON. Se pueden abrir con cualquier editor de texto. Esta guía explica cada uno, para qué sirve y cómo editarlo.

| Archivo | Qué controla | Quién lo usa |
|---|---|---|
| `~\.lv_hub.json` | Idioma, tema y colores | Hub, CamiLab y demás herramientas |
| `~\.cal_mod.json` | Calibración de cada placa | Hub |
| `~\CamiLab\bloques\*.json` | Bloques propios para mandar comandos | CamiLab |
| `*.cami` | Un instrumento de CamiLab | CamiLab |
| `*.camp` | Un proyecto de CamiLab | CamiLab |

> Antes de editar a mano, cierra la herramienta y haz una copia del archivo. Si el JSON queda mal escrito (una coma de más, una comilla sin cerrar), la herramienta lo ignora y vuelve a los valores por defecto.

---

## 1. `.lv_hub.json`: idioma, tema y colores

Ruta: `~\.lv_hub.json`. Se crea solo la primera vez que cambias el idioma o el tema desde el menú.

### Claves

| Clave | Valores | Para qué sirve |
|---|---|---|
| `lang` | `"es"` o `"en"` | Idioma de la interfaz |
| `theme` | `"light"`, `"dark"` o `"custom"` | Tema de color |
| `custom_theme` | objeto con colores | Colores del tema `custom` |

El idioma también se puede forzar por línea de comandos con `--lang en`, sin tocar el archivo.

### Colores del tema personalizado

Con `"theme": "custom"` se parte del tema claro y se cambian solo los colores que pongas en `custom_theme`. Las claves válidas son:

| Clave | Qué colorea |
|---|---|
| `bg` | Fondo de las ventanas |
| `surface` | Paneles y tarjetas |
| `text` | Texto principal |
| `text2` | Texto secundario |
| `accent` | Color de acento (selecciones, enlaces) |
| `screen` | Fondo de las gráficas (la pantalla negra) |
| `signal` | Color de la curva en las gráficas |
| `alert` | Errores y avisos |

Los valores son colores en hexadecimal (`"#rrggbb"`). Una clave que no esté en la lista se ignora.

### Ejemplo: tema oscuro con acento naranja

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

Si `theme` es `custom` y no hay `custom_theme`, se usan los colores del tema claro.

---

## 2. `.cal_mod.json`: calibración de la placa

Ruta: `~\.cal_mod.json`. Lo escribe el Hub cuando calibras una placa; no hace falta crearlo a mano. Sirve para corregir las lecturas del ADC y el valor de Vref de **esa** placa.

### Estructura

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

| Clave | Para qué sirve |
|---|---|
| `boards` | Una entrada por tipo de placa (`ESP32`, `UNO`, etc.) |
| `vref` | Vref medido, de 1 a 6 V. Si no está, se usa el nominal de la placa |
| `rref` | Resistencia de referencia para medir ohmios, de 1 Ω a 10 MΩ. Por defecto 2200 |
| `ai` | Calibración por canal analógico, con la clave igual al número de canal |
| `a` y `b` | Recta de corrección: voltaje = `a` × cuentas + `b` |
| `pts` | Puntos medidos durante la calibración |
| `date` | Cuándo se calibró |

### Cuándo editarlo

- **Para quitar una calibración:** borra la entrada del canal dentro de `ai`, o borra todo el archivo para volver a los valores de fábrica.
- **Para llevar la calibración a otro PC:** copia el archivo.
- No es necesario cambiar `a` y `b` a mano: se calculan con dos puntos desde el Hub.

---

## 3. `~\CamiLab\bloques\*.json`: bloques propios

Sirven para agregar a CamiLab un bloque que manda un comando del protocolo que no tiene bloque propio. Cada archivo JSON define un bloque. Al abrir CamiLab aparecen en la categoría **Personalizados** de la paleta.

Se pueden crear y editar desde la ventana **Bloques personalizados** de CamiLab, o a mano en esa carpeta. El nombre del archivo (sin `.json`) es el identificador del bloque; cámbialo con cuidado, porque los instrumentos guardados usan ese nombre.

### Campos

| Campo | Obligatorio | Descripción |
|---|---|---|
| `nombre` | Sí | Texto que se ve en la paleta y en el bloque |
| `cmd` | Sí | Byte del comando, de `0x00` a `0xFF` (acepta `"0x30"` o decimal) |
| `entradas` | No | Lista de pares `[nombre, tipo]`. Tipos: `num` (un byte, 0 a 255) o `str` (texto) |
| `respuesta` | No | Cómo se interpreta lo que contesta la placa (ver tabla). Por defecto `ack` |
| `sym` | No | Texto corto que se dibuja dentro del bloque |
| `doc` | No | Descripción que aparece como ayuda |

Todos los bloques tienen además la terminal `sesión` de entrada y de salida, para el orden de ejecución.

### Tipos de respuesta

| `respuesta` | La placa contesta | Salida del bloque |
|---|---|---|
| `ack` | `AA` (bien) o `XX` (error) | `ok`, booleano |
| `dig` | `A0` o `A1` | `valor`, booleano |
| `int` | Un número y salto de línea | `valor`, número |
| `line` | Texto y salto de línea | `valor`, texto |

### Ejemplo 1: comando sin respuesta de datos

Un comando `0x30` que enciende un relé en el canal que indiques:

`~\CamiLab\bloques\rele.json`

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

### Ejemplo 2: comando que devuelve un número

Un comando `0x31` que lee un sensor y contesta con un entero:

`~\CamiLab\bloques\sensor_x.json`

```json
{
  "nombre": "Sensor X",
  "cmd": "0x31",
  "entradas": [["canal", "num"]],
  "respuesta": "int",
  "sym": "SX"
}
```

### Ejemplo 3: comando con texto

Un comando `0x32` que manda un mensaje a un display y confirma:

`~\CamiLab\bloques\mensaje.json`

```json
{
  "nombre": "Mensaje",
  "cmd": "0x32",
  "entradas": [["texto", "str"]],
  "respuesta": "ack",
  "doc": "Muestra un texto en el display"
}
```




## Resumen: qué editar según lo que quieras

| Quiero... | Edito |
|---|---|
| Cambiar el idioma | `lang` en `.lv_hub.json` |
| Cambiar los colores de la interfaz | `custom_theme` en `.lv_hub.json` |
| Mandar un comando nuevo desde CamiLab | un JSON en `~\CamiLab\bloques\` |
| Cambiar la placa de todo un proyecto | `port` en el `.camp` |
| Ajustar el texto o los límites de un instrumento | el `.cami` |
| Quitar una calibración mala | `.cal_mod.json` |

Ver también: [CamiLab](./CamiLab), [Hub](./Hub) y [Comunicación](./Comunicación-LabVIEW-ESP32).
