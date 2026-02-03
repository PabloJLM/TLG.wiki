# Configuración de Hardware

Una vez instalado el paquete y haber verificado que la paleta de controles y programación aparezcan en *LabVIEW*, debemos configurar la ESP32.

---

## Pasos para configurar el hardware

### 1. Conectar la placa ESP32
Conecta la placa ESP32 a tu computadora mediante un cable USB.

![Imagen: Conexión USB de ESP32]
<!-- TEMPLATE: Insert image showing ESP32 connected via USB cable to computer -->

---

### 2. Abrir LabVIEW
Inicia LabVIEW y espera a que cargue completamente.

![Imagen: Ventana inicial de LabVIEW]
<!-- TEMPLATE: Insert image showing LabVIEW startup screen -->

---

### 3. Acceder al menú Tools
En la barra de menú superior, haz clic en **Tools**.

![Imagen: Menú Tools en LabVIEW]
<!-- TEMPLATE: Insert image highlighting the Tools menu -->

---

### 4. Buscar LV_ESP32
Dentro del menú *Tools*, busca y selecciona la opción **LV_ESP32**.

![Imagen: Opción LV_ESP32 en el menú Tools]
<!-- TEMPLATE: Insert image showing LV_ESP32 option in Tools menu -->

---

### 5. Abrir la herramienta de configuración
Se abrirá la ventana de configuración de **LV_ESP32**.

![Imagen: Ventana de configuración LV_ESP32]
<!-- TEMPLATE: Insert image of LV_ESP32 configuration window -->

---

### 6. Seleccionar el puerto COM
En la ventana de configuración, identifica y selecciona el puerto COM al que está conectada tu placa ESP32.

![Imagen: Selección de puerto COM]
<!-- TEMPLATE: Insert image showing COM port selection dropdown -->

---

### 7. Seleccionar el modelo de ESP32
Elige el modelo específico de tu placa ESP32 de la lista desplegable (ej: ESP32 Dev Module, NodeMCU ESP32, etc.).

![Imagen: Selección de modelo ESP32]
<!-- TEMPLATE: Insert image showing ESP32 board model selection -->

---

### 8. Cargar el firmware
Haz clic en el botón **Upload Firmware** o **Cargar Firmware** para flashear el firmware de LV_ESP32 en la placa.

![Imagen: Botón de carga de firmware]
<!-- TEMPLATE: Insert image showing Upload Firmware button -->

---

### 9. Esperar la carga completa
Espera a que el proceso de carga se complete. Verás una barra de progreso o mensajes de estado.

![Imagen: Proceso de carga del firmware]
<!-- TEMPLATE: Insert image showing firmware upload progress bar -->

---

### 10. Verificar la configuración
Una vez completada la carga, cierra la ventana de configuración y abre uno de los ejemplos incluidos para verificar que la comunicación funciona correctamente.

![Imagen: Ejemplo ejecutándose]
<!-- TEMPLATE: Insert image showing a basic example running successfully -->

---

## Solución de problemas

- **No se detecta el puerto COM**: Verifica que los drivers USB-Serial estén instalados correctamente.
- **Error al cargar firmware**: Asegúrate de que ningún otro programa esté usando el puerto serial y que hayas seleccionado el modelo correcto de ESP32.
- **Timeout en la comunicación**: Verifica la velocidad de baudios (debe ser 115200) y que el cable USB esté en buen estado.

---

## Próximos pasos

Una vez configurado el hardware, puedes:
- Explorar los [Ejemplos](./Ejemplos)
- Revisar las [Funciones Disponibles](./Funciones-Disponibles)
- Consultar la [Comunicación LabVIEW ↔ ESP32](./Comunicación-LabVIEW-ESP32)
