# Preguntas Frecuentes (FAQ)

[English](./FAQ_English)

Esta sección responde las preguntas más comunes sobre el framework LV_ESP32.

---

## General

### ¿Qué es LV_ESP32?

LV_ESP32 es un framework educativo que conecta LabVIEW con placas Arduino y ESP32 por puerto serie. Permite instrumentación virtual —pines digitales, PWM, ADC, DAC, servos, NeoPixels, LCD I2C y comunicación inalámbrica ESP-NOW— sin programar la placa directamente.

### ¿Para qué nivel de usuario está diseñado?

- Estudiantes de ingeniería aprendiendo instrumentación virtual
- Personas con conocimientos básicos de LabVIEW
- Usuarios que desean prototipar rápidamente sin programar en C++

### ¿Es gratuito?

Sí, bajo licencia MIT: uso, modificación y distribución libres.

### ¿Qué cambió en esta versión?

El cambio grande es cómo se carga el firmware:

- **Ya no se usa esptool.** Ahora se usa **arduino-cli**, la herramienta oficial de Arduino, embebida dentro del proyecto.
- **Soporte multi-placa real.** El mismo protocolo corre en ESP32 y en Arduino AVR (UNO, Nano, Mega) gracias a una capa de abstracción de hardware (`lv_hal.h`).
- **ESP-NOW.** Comunicación inalámbrica entre placas, como comandos nuevos sobre el mismo puerto USB.
- **Todo desde interfaz gráfica.** No hace falta abrir una terminal ni PowerShell en ningún momento.

**El protocolo de comunicación no cambió.** Los VIs de versiones anteriores siguen funcionando sin modificación.

---

## Hardware

### ¿Qué placas son compatibles?

**Probadas con el firmware actual:**

| Placa | Notas |
|---|---|
| ESP32-WROVER | Todo funciona. Placa principal de las demos. |
| Arduino UNO R3 | Sin DAC. |

**Disponibles en el catálogo (configuradas, sin verificar en hardware todavía):**

| Placa | Notas |
|---|---|
| ESP32 Dev Module (WROOM) | Placa base del catálogo. Funcionaba completa con el firmware v2. |
| Arduino Nano | Sin DAC. Bootloader viejo. |
| ESP32-S3 DevKit | Sin DAC. |
| Arduino Nano ESP32 | Placa oficial de Arduino. Sin DAC. NeoPixel en otro pin. |
| Arduino MEGA 2560 | Sin DAC. |
| Variantes "+ ESP-NOW" | ESP32 y Nano ESP32, con radio activado. |

**No soportadas actualmente:** ESP32-C3 y ESP32-C6 (arquitectura RISC-V, no están en el catálogo), y STM32 (el código existe pero no se ha probado en hardware).

### ¿Qué significa "sin DAC"?

Que esa placa no tiene convertidor digital-analógico real. El comando de DAC responde error (`XX`) en vez de un valor inventado, y el resto de funciones trabajan normal. Solo el ESP32 clásico (WROOM/WROVER) tiene DAC real, en el GPIO26.

### ¿Los pines son los mismos en todas las placas?

No, y por eso el firmware los resuelve solo:

| | ESP32 | Arduino UNO | Nano ESP32 |
|---|---|---|---|
| NeoPixel | GPIO25 | pin 6 | D2 |
| Digital de prueba | GPIO4 | pin 4 | D4 |
| Analógico | GPIO34 | A0 (=14) | A0 |
| PWM | GPIO13 | pin 9 | D9 |
| DAC | GPIO26 | no tiene | no tiene |

### ¿Por qué el ADC de un Arduino UNO da los mismos valores que un ESP32?

Porque el firmware normaliza. El ADC del UNO es de 10 bits (0–1023) y el del ESP32 de 12 bits (0–4095); el firmware escala el del UNO para que **siempre** se devuelva 0–4095. Así un panel calibrado para ESP32 muestra lo mismo conectado a un UNO, sin tocar un solo VI.

### ¿Qué cable USB necesito?

Un **cable de datos**, no solo de carga. Si puedes transferir archivos entre tu teléfono y la PC con ese cable, sirve. Los cables de carga baratos solo llevan alimentación y no permiten programar.

### ¿Necesito instalar drivers?

Normalmente no: Windows 10/11 los instala solo. Si la placa no aparece en la lista de puertos:

- **CH340**: para placas con chip CH340G/CH340C — [descargar](https://sparks.gogo.co.nz/ch340.html)
- **CP2102**: para placas con chip CP2102 — [descargar](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

### ¿Puedo usar otra placa ESP32 (ESP32-CAM, M5Stack, TTGO…)?

Quizá, pero no está validada. Si la placa usa el mismo soporte `esp32:esp32` que ya instalas, basta agregar una entrada al catálogo de placas (ver [¿Cómo agrego una placa nueva?](#cómo-agrego-una-placa-nueva)); el firmware y los VIs no cambian. Placas con periféricos propios pueden compartir pines con funciones del firmware.

Las placas ESP32-C3 y ESP32-C6 son de otra arquitectura (RISC-V) y no están en el catálogo.

---

## Software

### ¿Qué versión de LabVIEW necesito?

**Mínima:** LabVIEW 2025 Q1. **Recomendada:** la más reciente.

LabVIEW Community Edition no se ha probado exhaustivamente (limitaciones con VI Package Manager).

### ¿Necesito instalar Arduino IDE o Python?

**No.** El proyecto trae su propio Python portable y descarga su propio arduino-cli. Nada se instala en tu usuario de Windows: todo queda dentro de la carpeta del proyecto.

Si ya tienes un arduino-cli instalado en el sistema, **el proyecto no lo usa a propósito** — así la versión queda fija y la carpeta sigue siendo portable.

### ¿Necesito conocimientos de Arduino o C++?

No. Todo se maneja desde LabVIEW con VIs gráficos.

### ¿Cómo cargo el firmware?

Con doble clic en `tools\lv_gui.bat` (también se puede lanzar desde un VI propio, ver [Configuración de Hardware](./Configuración-de-Hardware#opcional-abrir-la-ventana-desde-labview)). Se abre una ventana con dos opciones:

1. **Instalar dependencias** — se hace una sola vez, necesita internet. Descarga arduino-cli y el soporte de tu placa.
2. **Cargar firmware** — seleccionas placa y puerto, y presionas el botón.

Hay una segunda ventana aparte, `tools\lv_probe_gui.bat` (**Probar tarjeta**), que manda todos los comandos del protocolo a la placa y verifica las respuestas. Sirve para saber en 30 segundos si un problema es del firmware o del VI.

### ¿Cuánto tarda la primera instalación?

De 5 a 15 minutos. El soporte de ESP32 pesa cerca de 1 GB. El de Arduino AVR es mucho más rápido. Solo se hace una vez.

### ¿Puedo modificar el firmware?

Sí, es open source. Pero ten en cuenta que modificarlo puede romper la compatibilidad con los VIs, y conviene guardar un respaldo del original antes.

### ¿Cómo actualizo el firmware?

Repite **Cargar firmware** (`tools\lv_gui.bat`). El firmware nuevo sobrescribe el anterior; no hay que borrar nada antes.

### ¿Qué hago cuando cambio de placa?

1. Si es la primera vez que usas esa **familia** (por ejemplo, un UNO después de haber usado solo ESP32), corre **Instalar dependencias** eligiendo la nueva placa.
2. Corre **Cargar firmware** eligiendo la placa y el puerto nuevos.
3. En LabVIEW, elige el nuevo puerto en el recurso VISA. Los VIs son los mismos.
4. Revisa los **pines**: son distintos en cada placa (ver [Hardware compatible](./Hardware_compatible)).

### ¿Cómo sé qué firmware tiene mi placa?

Con el comando de identidad `0xEF`, que existe en todas las variantes. Responde algo como `LV,ESP32,2.1.0,-`: variante, versión del firmware y MAC (si tiene radio). Si no responde con ese formato, la placa no tiene este firmware o hay que volver a cargarlo.

### ¿Necesito internet para usarlo?

Solo la primera vez, para **Instalar dependencias**. Después, cargar el firmware y usar los VIs funciona sin conexión.

---

## Instalación del paquete

### No encuentro LV_ESP32 en VIPM

1. **Verifica la conexión a internet**: la instalación en línea la necesita.
2. **Actualiza VIPM** a la última versión.
3. **Instalación local**: descarga el `.vip` desde GitHub e instálalo con *File → Open Package File(s)*.
4. **Revisa tu versión de LabVIEW**: debe ser 2025 Q1 o superior.

### La instalación se detiene o falla

Causas comunes:

- Un antivirus bloquea la instalación
- Permisos insuficientes: abre VIPM **como administrador**
- LabVIEW abierto durante la instalación: ciérralo
- Poco espacio en disco

### Instalé el paquete pero la ventana de configuración no encuentra el sketch

Las carpetas `Config`, `firmware` y `tools` deben quedar **juntas, en la misma carpeta**. **Ver estado** (en **Instalar dependencias**) debe decir que encontró el sketch; si dice que falta, la instalación quedó incompleta: reinstala el paquete.

---

## Los archivos .bat no se ejecutan

Los `.bat` **sí son nativos de Windows** — se ejecutan con `cmd.exe`, que viene en todas las versiones. Si uno no corre, la causa es alguna de estas:

### 1. Windows bloqueó el archivo (la causa más común)

Si descargaste el proyecto como ZIP, Windows marca todos los archivos extraídos como "de origen externo" y bloquea su ejecución.

**Solución:** clic derecho sobre el archivo `.zip` **antes de extraerlo** → Propiedades → marca **Desbloquear** → Aceptar → extrae de nuevo.

Si ya lo extrajiste: clic derecho sobre cada `.bat` → Propiedades → **Desbloquear**.

### 2. SmartScreen muestra "Windows protegió su PC"

Presiona **Más información** → **Ejecutar de todas formas**. Es normal en scripts sin firma digital.

### 3. El proyecto está en OneDrive y los archivos son "solo en la nube"

Si la carpeta está sincronizada con OneDrive, algunos archivos pueden existir solo como marcador y no en disco. Se ven con un ícono de nube.

**Solución:** clic derecho sobre la carpeta del proyecto → **Conservar siempre en este dispositivo**. Espera a que termine de descargar.

### 4. El antivirus lo bloqueó

Algunos antivirus bloquean `.bat` que lanzan Python. Agrega la carpeta del proyecto a las exclusiones.

### 5. La ventana se abre y se cierra de inmediato

Significa que el `.bat` sí corrió, pero falló adentro. Para ver el error, abre la carpeta `tools`, mantén **Shift + clic derecho** en un espacio vacío → **Abrir ventana de PowerShell aquí**, y escribe el nombre del archivo. El mensaje quedará en pantalla.

Lo más frecuente aquí es que falte la carpeta `Config\python` (el proyecto se copió incompleto).

### 6. La ruta tiene espacios

Si llamas al `.bat` desde LabVIEW, la ruta **debe ir entre comillas**:

```
"C:\ruta\al\proyecto\tools\lv_gui.bat"
```

---

## El firmware no se instala

### "Falta arduino-cli" o "Falta el core"

No has corrido **Instalar dependencias**, o falló a mitad. Ábrelo y déjalo terminar. Necesita internet.

### La descarga falla o se queda a medias

Revisa la conexión. Si estás en una red institucional con proxy o firewall, puede estar bloqueando GitHub — prueba desde otra red.

### "Fallo la carga" / "Failed to connect"

1. **Cierra todo lo que pueda tener el puerto abierto**: Arduino IDE, monitores serie, y cualquier VI de LabVIEW que haya abierto la conexión.
2. **Prueba otro cable** — que sea de datos.
3. En algunas placas ESP32 hay que **mantener presionado el botón BOOT** mientras empieza la carga.
4. **Prueba otro puerto USB**, preferiblemente uno directo de la PC y no de un hub sin alimentación.

### "Access is denied" o "el puerto está ocupado"

Otro programa tiene el puerto tomado. Cierra Arduino IDE, monitores serie y los VIs que estén corriendo.

### El firmware carga pero la placa no responde al PING

Desconecta y reconecta el USB, y vuelve a probar con **Probar tarjeta**. Si sigue sin responder, vuelve a cargar el firmware.

### La compilación falla con "not installed" o "3rd party"

Falta el soporte de esa placa. Abre **Instalar dependencias** seleccionando la placa correcta.

---

## Uso y funcionalidad

### ¿Cómo funciona el protocolo?

Un byte de comando, sus parámetros, y siempre dos bytes de respuesta:

```
LabVIEW  ── VISA serie ──>  0x01 [pin][valor]  ──>  placa
LabVIEW  <──────────────    'A' 'A'            <──
```

`AA` significa que salió bien; `XX` que hubo un error o que esa placa no puede hacerlo. Las únicas excepciones son la lectura digital (devuelve `A` más el valor) y la analógica (devuelve el número como texto).

Es abierto y son dos bytes: cualquier lenguaje que abra un puerto serie puede hablarlo. Las pruebas de este proyecto están escritas en Python.

### ¿Qué es ESP-NOW y cómo lo uso?

Comunicación directa entre placas ESP32 sin router, sin WiFi y sin configurar IPs. Se activa cargando una variante del firmware marcada **"+ ESP-NOW"** en el selector de placas.

Los comandos son parte del mismo protocolo por USB: enviar a una MAC, recibir sin bloquear, y fijar el canal. Guía completa en [ESP-NOW](./ESP-NOW). Para transmitir a todas las placas a la vez se usa la MAC de difusión `FF:FF:FF:FF:FF:FF`.

**Ojo:** con el radio encendido, los pines del ADC2 del ESP32 (GPIO 0, 2, 4, 12, 13, 14, 15, 25, 26, 27) no pueden leerse. El firmware devuelve `-1` en vez de un número inventado. Usa pines del ADC1 (GPIO 32 a 39) cuando trabajes con ESP-NOW.

### ¿Y WiFi/MQTT?

No están en esta versión. La comunicación inalámbrica se resuelve con ESP-NOW, que es más simple, no necesita infraestructura de red y es suficiente para el caso de uso educativo.

### ¿Puedo controlar varias placas desde un mismo VI?

Sí:

1. Abre una conexión separada para cada placa, cada una en su puerto COM
2. Mantén las referencias separadas
3. Cierra cada conexión al terminar

### ¿Cuál es la velocidad máxima?

La velocidad de baudios es **115200**. En la práctica se alcanzan **100 a 500 Hz** de lectura, limitado por el ida y vuelta del USB y por LabVIEW, no por la placa.

Para temperatura, luz, presión o posición sobra. Para audio o vibración, no — ahí necesitas procesar localmente en la placa.

### ¿Puedo leer varios sensores a la vez?

Las lecturas son **secuenciales**, no simultáneas: la placa procesa un comando a la vez. Usa un loop en LabVIEW y considera que la velocidad total se reparte entre los sensores.

### ¿Los NeoPixels funcionan con cualquier pin?

El pin viene predefinido por placa (GPIO25 en ESP32, pin 6 en AVR) y puede cambiarse al compilar, sin editar el código, mediante una bandera en el catálogo de placas.

El firmware admite hasta **16 pixeles** en cadena. Si tu tira tiene menos, no pasa nada: los índices sobrantes simplemente no iluminan.

---

## Problemas comunes

### Un VI tarda varios segundos en responder

Casi siempre es el **VISA Read esperando más bytes de los que la placa va a mandar**, hasta que se agota el timeout de la sesión.

Revisa el terminal **byte count** del VISA Read: para casi todos los comandos debe ser exactamente **2**. Si dice otra cosa, el Read se queda esperando bytes que nunca llegan.

Si el retraso también afecta al botón de Stop de un While Loop, es prueba casi definitiva: la llamada bloqueada impide que el loop revise la condición de paro.

**Prueba de descarte:** corre **Probar tarjeta**. Si ahí todo responde rápido, el firmware está bien y el problema está en el VI.

### "Error de timeout" al ejecutar un VI

1. **Puerto COM incorrecto** — verifica cuál es en la lista de puertos
2. **Firmware no cargado** — cárgalo y verifica con Probar tarjeta
3. **Cable USB de solo carga** — prueba otro
4. **Otro programa usando el puerto** — cierra Arduino IDE y monitores serie
5. **Timeout muy corto** — mínimo 1000 ms recomendado

### El puerto COM cambió de número

Windows reasigna el número al reconectar el USB, sobre todo con chips CH340 y CP2102.

Usa siempre el **selector desplegable de recurso VISA** en el panel frontal, nunca el COM escrito a mano. Si el desplegable no muestra la placa, presiona **Refresh** dentro del mismo desplegable.

### LabVIEW ya no ve la placa después de desconectar el USB en caliente

NI-VISA guarda en caché la lista de recursos y la entrada queda huérfana. En orden:

1. **Refresh** dentro del desplegable de recurso VISA en el VI
2. Desconecta y reconecta el USB, espera 3 segundos, Refresh otra vez
3. **Cierra LabVIEW por completo y ábrelo de nuevo** — libera la sesión VISA que quedó colgada
4. En NI MAX: selecciona *Devices and Interfaces* y presiona **F5**
5. Administrador de dispositivos → *Puertos (COM y LPT)* → clic derecho en el puerto → **Deshabilitar dispositivo**, esperar 2 segundos, **Habilitar dispositivo**

### Error 267 al abrir la interfaz de configuración desde LabVIEW

Ocurre en `System Exec.vi` cuando el terminal **working directory** está cableado a un string **vacío**. Windows trata la cadena vacía como directorio inválido, no como "sin especificar".

**Solución:** deja ese terminal **completamente sin cablear**, o cabléalo a la carpeta raíz del proyecto (sin comillas y sin barra al final).

### El Arduino UNO o Nano se reinicia solo o se comporta raro

El UNO y el Nano tienen solo 2 KB de RAM. Revisa en el registro de **Cargar firmware** la línea `Global variables use … bytes (…%) of dynamic memory`. Si pasa de **75 %**, la placa va justa y puede reiniciarse. Esto suele ocurrir si se agregaron librerías o variables al sketch.

### Los valores del ADC son ruidosos o inestables

1. Filtra en LabVIEW (promedio móvil)
2. Capacitor de 0.1 µF entre el pin ADC y GND
3. Evita cables largos: actúan como antena
4. No alimentes sensores desde pines de la placa; usa una fuente estable
5. El ADC del ESP32 **no es lineal cerca de cero** — calíbralo con dos puntos conocidos si necesitas precisión

### El ADC devuelve siempre -1

Estás leyendo un pin del ADC2 con el radio de ESP-NOW encendido. Cambia a un pin del ADC1 (GPIO 32 a 39).

### El servo se mueve erráticamente

1. **Alimentación insuficiente** — no alimentes el servo desde la placa; usa fuente externa de 5 V con GND común
2. **Ángulo fuera de rango** — debe estar entre 0 y 210°
3. **Comandos muy seguidos** — agrega un pequeño retardo entre posiciones

### La pantalla LCD I2C no muestra nada

1. Verifica la dirección I2C (normalmente 0x27 o 0x3F)
2. Revisa SDA y SCL
3. Ajusta el potenciómetro de contraste
4. Verifica que el backlight encienda

### El NeoPixel enciende pero siempre en blanco

Algunos módulos vendidos como WS2812B traen un cuarto canal blanco (tipo SK6812) y esperan 4 bytes por pixel en vez de 3. El desfase resultante hace que todo se vea blanco sin importar el color enviado.

Antes de tocar nada, confirma cuántos LEDs están **realmente soldados** en la tira: si mandas color a 10 pixeles y solo encienden 3, probablemente solo hay 3 chips montados — la cadena se corta físicamente donde falta uno, porque cada chip retransmite la señal al siguiente.

---

## Desarrollo y contribuciones

### ¿Cómo agrego una placa nueva?

Son unas cinco líneas en el catálogo de placas (`BOARDS` en `tools/lv_core.py`): nombre, FQBN, core, librerías y banderas de compilación. No hay que tocar el firmware ni los VIs.

### ¿Cómo agrego una función nueva?

Un `case` nuevo en el firmware con un código de comando libre, y el VI de LabVIEW que lo llama. El resto del protocolo no se toca.

### ¿Cómo reporto un bug?

1. **GitHub Issues**: [crear un issue](../../issues)
2. **Email**: pablo.lopezmazariegos@galileo.edu

Incluye versión de LabVIEW, modelo de placa, pasos para reproducirlo y capturas si es posible. Si puedes, adjunta la salida de **Probar tarjeta**: dice de inmediato si el problema es del firmware o del VI.

### ¿Puedo contribuir?

Sí. Nuevas funciones, corrección de bugs, documentación, ejemplos y traducciones son bienvenidos. Escribe a pablo.lopezmazariegos@galileo.edu para coordinar.

---

## Soporte

### ¿Dónde obtengo ayuda?

**Estudiantes de Universidad Galileo:** consulta primero con tu catedrático. Email: pablo.lopezmazariegos@galileo.edu

**Otros usuarios:** email o GitHub Issues. Revisa primero esta FAQ y la documentación.

---

## Recursos adicionales

### ¿Dónde encuentro más ejemplos?

- [Sección de Ejemplos](./Ejemplos)
- La carpeta `Examples` del paquete, con los VIs listos para abrir

### ¿Hay comunidad de usuarios?

Por ahora el proyecto está en etapa educativa dentro de Universidad Galileo. Hay planes de abrir una comunidad más amplia en el futuro.

### ¿Hay video tutoriales?

Todavía no hay tutoriales en video oficiales; están planeados para versiones futuras.

### ¿Puedo usarlo en proyectos comerciales?

Sí, la licencia MIT lo permite. Mantén el crédito a los autores originales. El proyecto se entrega "tal cual", sin garantías.

---

**¿No encontraste tu respuesta?**  
📧 pablo.lopezmazariegos@galileo.edu