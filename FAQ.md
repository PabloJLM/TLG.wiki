# Preguntas Frecuentes (FAQ)

[English](./FAQ_English)

## General

### Qué es TLG

Un framework educativo que conecta LabVIEW con placas ESP32, Arduino y Nucleo por puerto serie. Permite usar pines digitales, PWM, entradas analógicas, DAC, servos, NeoPixels y LCD I2C sin programar la placa.

### Para quién está pensado

Estudiantes de ingeniería que aprenden instrumentación virtual y personas con conocimientos básicos de LabVIEW que quieren prototipar sin programar en C++.

### Es gratuito

Sí, bajo licencia MIT.

### Qué cambió en esta versión

- LabVIEW manda **números de canal** y el firmware los traduce al pin de cada placa. El mismo VI sirve en todas las placas.
- Los firmwares vienen **ya compilados** en `firmware\bin`. No hace falta instalar Arduino IDE, PlatformIO ni arduino-cli.
- Se carga el firmware con un programa con ventana (`scripts\Flasher.bat`) que usa esptool, dfu-util y avrdude incluidos en el proyecto.
- Hay una variante ONLINE con WiFi, FTP y tarjeta SD para ESP32.
- Hay un generador de funciones por hardware en el DAC de la ESP32 Wrover.
- Hay herramientas de escritorio en Python, el TLG Instrument Manager y MiLOVIP, y un programa para probar la placa sin LabVIEW (TLG CLI). Ver [Herramientas de escritorio](./Herramientas).

Los VIs de versiones anteriores que mandaban el número de pin no son compatibles con el protocolo nuevo.

## Hardware

### Qué placas son compatibles

ESP32 Wrover, Arduino Nano ESP32, Nucleo F303K8, Arduino Uno y Arduino Nano. Ver [Hardware compatible](./Hardware_compatible). Están verificados en hardware el ESP32 Wrover, el Nano ESP32, el Uno y el Nano (variante base). La Nucleo F303K8 y las variantes ONLINE compilan y están pendientes de verificar.

### Los pines son los mismos en todas las placas

No, pero no tienes que preocuparte: LabVIEW usa el número de canal y cada placa lo asigna a su propio pin. Consulta la tabla de tu placa para saber dónde conectar.

### Por qué una lectura analógica de un Uno llega hasta 1023 y la de un ESP32 hasta 4095

Porque el firmware devuelve las cuentas del ADC sin escalar. El Uno y el Nano tienen ADC de 10 bits (0 a 1023) y el ESP32, el Nano ESP32 y la Nucleo de 12 bits (0 a 4095). Para obtener voltios, divide entre el máximo de tu placa y multiplica por Vref.

### Qué significa que una placa no tenga DAC

Que no tiene convertidor digital-analógico real. El comando de salida analógica responde `XX` y las demás funciones funcionan normal.

### Qué cable USB necesito

Uno de **datos**. Los cables de solo carga no permiten programar la placa.

### Necesito instalar drivers

Normalmente no. Si la placa no aparece como puerto COM, instala el driver [CH340](https://sparks.gogo.co.nz/ch340.html) o [CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers) según el chip de tu placa.

### Puedo usar otra placa ESP32

Puede funcionar, pero no está validada: el firmware necesita una tabla de canales para esa placa y compilarse de nuevo.

## Software

### Qué necesito instalar

LabVIEW, NI-VISA y VIPM para instalar el paquete (o el proyecto descomprimido si lo descargas como ZIP). Python no hace falta instalarlo: el proyecto trae su propio Python y las herramientas de escritorio instalan PyQt5 la primera vez (requiere internet).

### Cómo cargo el firmware

Abre `scripts\Flasher.bat`, elige la placa y el puerto, y presiona **Cargar firmware**. Ver [Configuración de Hardware](./Configuración-de-Hardware).

### Cómo actualizo el firmware

Repite la carga. El firmware nuevo sobrescribe el anterior.

### Qué hago al cambiar de placa

1. Carga el firmware de la nueva placa.
2. En LabVIEW elige el nuevo puerto en el recurso VISA.
3. Revisa a qué pin corresponde cada canal en esa placa.

Los VIs son los mismos.

### Cómo sé qué firmware tiene mi placa

Con el comando de identidad `EF` (ejemplo `Board_Info_Ex.vi`). Responde una línea que empieza con `LV,` e incluye la variante, la versión, la placa y la cantidad de canales de cada tipo. Si no responde con ese formato, la placa no tiene este firmware.

### Necesito internet

Solo la primera vez que abres una herramienta de escritorio (carga, TLG Instrument Manager o MiLOVIP), para instalar PyQt5.

### Puedo modificar el firmware

Sí, es código abierto, pero necesitas compilarlo con PlatformIO (proyecto `platformio.ini` del repositorio). Modificarlo puede romper la compatibilidad con los VIs.

### Puedo usar la placa sin LabVIEW

Sí. El TLG Instrument Manager ofrece instrumentos virtuales y MiLOVIP un editor de bloques, los dos en Python y con el mismo protocolo. Ver [Herramientas de escritorio](./Herramientas).

### Cómo pruebo sin una placa

El TLG Instrument Manager y MiLOVIP tienen un simulador, una placa virtual que responde el mismo protocolo. En el TLG Instrument Manager se elige Simulador en la lista de puertos. Sirve para aprender la interfaz, no para medir.

### Qué son TLG Instrument Manager y MiLOVIP

Son dos herramientas de escritorio. [TLG Instrument Manager](./Hub) reúne los instrumentos virtuales y [MiLOVIP](./MiLOVIP) es el editor visual de bloques.

## Instalación del paquete

### No encuentro TLG en VIPM

1. Verifica la conexión a internet: la instalación en línea la necesita.
2. Actualiza VIPM a la última versión.
3. Usa la instalación local: descarga el `.vip` desde Releases e instálalo con File, Open Package File(s).
4. Revisa tu versión de LabVIEW: debe ser 2025 Q1 o superior.

### La instalación se detiene o falla

Causas comunes: un antivirus bloquea la instalación, permisos insuficientes (abre VIPM como administrador), LabVIEW abierto durante la instalación (ciérralo) o poco espacio en disco.

## Los archivos .bat no se ejecutan

### Windows bloqueó el archivo

Si descargaste el proyecto como ZIP, Windows marca los archivos como de origen externo. Haz clic derecho sobre el `.zip` antes de extraerlo, Propiedades, marca **Desbloquear** y extrae de nuevo.

### SmartScreen muestra un aviso

Presiona **Más información** y luego **Ejecutar de todas formas**.

### El proyecto está en OneDrive

Algunos archivos pueden estar solo en la nube. Haz clic derecho sobre la carpeta y elige **Conservar siempre en este dispositivo**.

### El antivirus lo bloquea

Agrega la carpeta del proyecto a las exclusiones.

### La ventana se abre y se cierra de inmediato

El `.bat` corrió pero falló. Abre PowerShell en la carpeta `tools` (Shift y clic derecho, **Abrir ventana de PowerShell aquí**) y ejecuta el archivo desde ahí para ver el mensaje. Lo más común es que falte la carpeta `Config\python` porque el proyecto se copió incompleto.

### La ruta tiene espacios

Si llamas al `.bat` desde LabVIEW, la ruta debe ir entre comillas.

## Problemas al cargar el firmware

### "Failed to connect" o falla la carga

1. Cierra todo lo que pueda tener el puerto abierto (monitores serie, VIs de LabVIEW).
2. Prueba otro cable, que sea de datos.
3. En algunas placas ESP32 hay que mantener presionado el botón BOOT al empezar la carga.
4. Prueba otro puerto USB, mejor uno directo de la computadora que uno de un hub sin alimentación.

### "Access is denied" o el puerto está ocupado

Otro programa tiene el puerto. Ciérralo.

### Nano ESP32 no carga

Pon la placa en modo DFU (doble toque al botón RESET) y repite la carga.

### Nucleo F303K8

La carga copia el archivo a la unidad `NODE_F303K8`. Si la unidad no aparece, reconecta la placa.

### Arduino Nano no carga

Los Nano con bootloader viejo usan 57600 baudios. El programa ya lo usa para el Nano; si tu placa es de las nuevas, prueba con la opción de Uno.

### El firmware carga pero la placa no responde al ping

Desconecta y reconecta el USB y repite. Si sigue igual, vuelve a cargar el firmware.

## Uso y funcionalidad

### Cómo funciona el protocolo

Un byte de comando, sus parámetros, y casi siempre dos bytes de respuesta (`AA` correcto, `XX` error). Ver [Comunicación](./Comunicación-LabVIEW-ESP32).

### Puedo controlar varias placas desde un mismo VI

Sí. Abre una conexión separada para cada placa, cada una en su puerto, y ciérralas al terminar.

### Cuál es la velocidad máxima

115200 baudios. En la práctica se alcanzan de 100 a 500 lecturas por segundo, limitadas por el USB y por LabVIEW. Es suficiente para temperatura, luz o posición, pero no para audio o vibración. El TLG Instrument Manager y MiLOVIP usan el mismo enlace, así que tienen el mismo límite.

### Puedo leer varios sensores a la vez

Las lecturas son secuenciales. Usa un ciclo en LabVIEW; la velocidad se reparte entre los sensores.

### Los NeoPixels funcionan en cualquier pin

Cada placa tiene dos opciones de pin para la tira, que se eligen con el comando `0A`. Se admiten hasta 16 pixeles.

### Qué es la variante ONLINE

Un firmware para ESP32 que agrega WiFi, un servidor FTP y tarjeta SD. Se carga igual que el firmware normal y usa los comandos `C1` a `C6`. En ella, los pines de la SD dejan de estar disponibles como DI y DO, y los pines ADC2 devuelven `-1` mientras el WiFi está conectado.

## Problemas comunes

### Un VI tarda varios segundos en responder

Casi siempre el VISA Read espera más bytes de los que la placa envía. Para casi todos los comandos el conteo de bytes debe ser exactamente 2; para analógico, identidad y estado, usa una lectura hasta el salto de línea (`CMDLinea.vi`).

### Error de timeout

Verifica el puerto COM, que el firmware esté cargado, que el cable sea de datos y que ningún otro programa use el puerto. Usa un timeout de al menos 1000 ms.

### La placa responde XX a todo

Lo más común es mandar un byte mal formado. Si usas controles numéricos en hexadecimal, `F0` es un solo valor; no lo partas en dos casillas.

### Error 1073676294 en VISA Read

Es la advertencia `0x3FFF0006` (se alcanzó el conteo máximo de bytes). No es un error. Lo mismo `0x3FFF0005` (se encontró el caracter terminador).

### El puerto COM cambió de número

Windows puede reasignarlo al reconectar. Usa siempre el selector de recurso VISA y presiona **Refresh** si no aparece.

### LabVIEW no ve la placa después de desconectar el USB

1. **Refresh** en el selector de recurso VISA.
2. Reconecta el USB, espera 3 segundos y Refresh otra vez.
3. Cierra LabVIEW por completo y ábrelo de nuevo.
4. En NI MAX, selecciona Devices and Interfaces y presiona F5.

### Los valores del ADC son ruidosos

Filtra en LabVIEW (promedio móvil), agrega un capacitor de 0.1 uF entre el pin y GND, usa cables cortos y alimenta los sensores desde una fuente estable. El ADC del ESP32 no es lineal cerca de cero.

### El servo se mueve erráticamente

Alimenta el servo con una fuente externa de 5 V con tierra común, usa ángulos de 0 a 180 y deja un pequeño retardo entre comandos.

### La pantalla LCD I2C no muestra nada

Verifica la dirección I2C (0x27 o 0x3F), las conexiones SDA y SCL, el potenciómetro de contraste y el backlight.

### El NeoPixel enciende siempre en blanco

Algunas tiras vendidas como WS2812B son en realidad de cuatro canales (tipo SK6812) y se desfasan con tres bytes por pixel. También confirma cuántos LEDs están realmente soldados: si la cadena se corta en un punto, los siguientes no encienden.

### El Arduino Uno o Nano se reinicia solo

Tienen solo 2 KB de RAM. Evita agregar librerías o variables grandes al firmware.

## Desarrollo y contribuciones

### Cómo reporto un error

En GitHub Issues o por correo a pablo.lopezmazariegos@galileo.edu. Incluye versión de LabVIEW, placa, pasos para reproducirlo y capturas si es posible.

### Puedo contribuir

Sí: funciones, correcciones, documentación, ejemplos y traducciones. Escribe a pablo.lopezmazariegos@galileo.edu para coordinar.

### Puedo usarlo en proyectos comerciales

Sí, la licencia MIT lo permite. Mantén el crédito a los autores. El proyecto se entrega tal cual, sin garantías.

## Soporte

Estudiantes de Universidad Galileo: consulten primero con su catedrático. Otros usuarios: correo o GitHub Issues, después de revisar esta FAQ.

Contacto: pablo.lopezmazariegos@galileo.edu
