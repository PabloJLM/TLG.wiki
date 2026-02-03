# Configuración de Hardware

Una vez instalado el paquete LV_ESP32 y verificado que las paletas de controles y programación aparezcan en LabVIEW, es momento de configurar tu placa ESP32 para que pueda comunicarse correctamente con el framework.

---

## Requisitos previos

Antes de comenzar, asegúrate de tener:
- ✅ LabVIEW 2025 Q1 o superior instalado
- ✅ Paquete LV_ESP32 instalado vía VIPM
- ✅ Placa ESP32 compatible (recomendado: ESP32-WROOM o ESP32-WROVER)
- ✅ Cable USB de datos (no solo de carga)
- ✅ Drivers USB-Serial instalados (generalmente se instalan automáticamente)

---

## Pasos para configurar el hardware

### Paso 1: Conectar la placa ESP32

Conecta tu placa ESP32 a la computadora mediante un cable USB. Asegúrate de que el cable sea de **datos y carga**, no solo de carga.

<p align="center">
  <img alt="ESP32 conectada por USB" src="https://github.com/user-attachments/assets/af2238cd-bb8e-4fad-bbd9-dfdfa72c4a73" />
</p>

> 💡 **Consejo**: Si es la primera vez que conectas la placa, Windows puede tardar unos segundos en instalar los drivers automáticamente.

---

### Paso 2: Abrir LabVIEW

Inicia LabVIEW y espera a que cargue completamente la interfaz principal.

<p align="center">
  <img width="833" height="553" alt="Pantalla principal de LabVIEW" src="https://github.com/user-attachments/assets/8b67b05a-dc64-42c6-b086-9db374ef0510" />
</p>

---

### Paso 3: Acceder al menú Tools

En la barra de menú superior de LabVIEW, haz clic en **Tools**.

<p align="center">
  <img width="832" height="544" alt="Menú Tools en LabVIEW" src="https://github.com/user-attachments/assets/e1841419-fc02-4c17-a30f-aacd21b41dc5" />
</p>

---

### Paso 4: Navegar a la configuración de LV_ESP32

Dentro del menú **Tools**, busca y selecciona:
1. **Config**
2. Luego selecciona **Firmware_V2**

Esto abrirá la herramienta de instalación de firmware para tu ESP32.

---

### Paso 5: Ventana de instalación de firmware

Se abrirá la ventana principal de configuración del firmware LV_ESP32.

<p align="center">
  <img width="1037" height="590" alt="Ventana de instalación de firmware" src="https://github.com/user-attachments/assets/8b5fb8eb-8b54-4bad-9e92-016cb7ed6c82" />
</p>

---

### Paso 6: Seleccionar el puerto COM

En el selector de puerto COM, identifica y selecciona el puerto al que está conectada tu placa ESP32.

<p align="center">
  <img width="469" height="246" alt="Selector de puerto COM" src="https://github.com/user-attachments/assets/759c3a4c-a512-4e80-b5b6-1c40d496541b" />
</p>

> ⚠️ **Importante**: Debes seleccionar el puerto **antes** de iniciar la instalación del firmware.

**¿Cómo identificar el puerto correcto?**
- En Windows, generalmente aparece como `COM3`, `COM4`, etc.
- Si no estás seguro, desconecta la ESP32, observa los puertos disponibles, vuelve a conectarla y nota cuál puerto nuevo aparece.

---

### Paso 7: Iniciar la instalación

Una vez seleccionado el puerto correcto:
1. Presiona el botón **Subir Firmware** (o usa **Ctrl+R** para ejecutar el VI)

<p align="center">
  <img width="1041" height="600" alt="Botón subir firmware" src="https://github.com/user-attachments/assets/af8d502a-16d4-4567-82a6-f4ad4a391d61" />
</p>

---

### Paso 8: Proceso de instalación

Durante la instalación, se abrirá una ventana de **línea de comandos (CMD)**. 

> ✅ **Esto es completamente normal y seguro**. LabVIEW utiliza `System Exec.vi` para ejecutar comandos de Windows necesarios para flashear el firmware en la ESP32.

**No cierres esta ventana**, se cerrará automáticamente al finalizar.

---

### Paso 9: Monitorear el progreso

Espera a que el proceso de carga se complete. En la interfaz verás:
- 📊 Una barra de progreso
- 💡 Indicador de "Instalando" encendido
- 📝 Mensajes de estado en tiempo real

<p align="center">
  <img width="1029" height="584" alt="Progreso de instalación" src="https://github.com/user-attachments/assets/817aa38d-8704-49d8-a4a6-5af92a279cb4" />
</p>

⏱️ **Tiempo estimado**: 30-60 segundos dependiendo de tu computadora.

---

### Paso 10: Verificar la instalación

Una vez completada la carga del firmware, es momento de verificar que todo funciona correctamente.

#### Abrir la herramienta de prueba

1. Ve a **Tools → Config → Test_Firmware**
2. Selecciona el mismo puerto COM que usaste para la instalación
3. Presiona **Start**

<p align="center">
  <img width="823" height="546" alt="Test Firmware" src="https://github.com/user-attachments/assets/299527f4-4e97-4a48-b33f-049172e5b083" />
</p>

#### Resultados esperados

Si el firmware se instaló correctamente:
- ✅ Un indicador se encenderá
- ✅ Aparecerá un mensaje con el resumen de las pruebas realizadas

> 📝 **Nota sobre WiFi**: En la versión 2.0.0.1 (enero 2026), la función de WiFi está **deshabilitada** debido a problemas con el compilador. Es **normal** que el indicador de **"Modo Online"** no se encienda.

---

## Solución de problemas

### ❌ No se detecta el puerto COM

**Posibles causas y soluciones**:
- **Drivers no instalados**: Descarga e instala los drivers CH340 o CP2102 según el chip de tu placa
  - [Driver CH340](https://sparks.gogo.co.nz/ch340.html)
  - [Driver CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- **Cable defectuoso**: Prueba con otro cable USB de datos
- **Puerto USB dañado**: Intenta conectar en otro puerto USB de tu computadora

### ❌ Error al cargar firmware

**Soluciones**:
1. **Cierra cualquier programa** que pueda estar usando el puerto serial (Arduino IDE, PuTTY, monitor serial, etc.)
2. **Desconecta y reconecta** la ESP32
3. **Presiona el botón BOOT** en la placa mientras subes el firmware (solo si el problema persiste)
4. Verifica que seleccionaste el **puerto correcto**

### ❌ El test de firmware falla

**Pasos de diagnóstico**:
1. **Desconecta** la ESP32 del USB
2. Espera 5 segundos
3. **Vuelve a conectar** la ESP32
4. **Ejecuta nuevamente** el VI de `Test_Firmware`
5. Si el problema persiste:
   - **Estudiantes de Universidad Galileo**: Contacta a tu catedrático
   - **Otros usuarios**: Escribe a pablo.lopezmazariegos@galileo.edu

### ❌ Timeout en la comunicación

**Verifica**:
- ✅ Velocidad de baudios configurada en **115200** (valor por defecto)
- ✅ Cable USB en buen estado y completamente insertado
- ✅ No hay interferencias electromagnéticas cercanas
- ✅ La ESP32 tiene alimentación suficiente (el LED de power debe estar encendido)

---

## Próximos pasos

Una vez configurado exitosamente tu hardware, te recomendamos:

1. 📚 **Explorar los ejemplos**: [Ir a Ejemplos](./Ejemplos)
2. 🔧 **Revisar las funciones**: [Funciones Disponibles](./Funciones-Disponibles)
3. 📡 **Entender el protocolo**: [Comunicación LabVIEW ↔ ESP32](./Comunicación-LabVIEW-ESP32)
4. ❓ **Consultar dudas**: [Preguntas Frecuentes (FAQ)](./FAQ)

---

## ¿Necesitas ayuda adicional?

- 📧 **Soporte técnico**: pablo.lopezmazariegos@galileo.edu
- 🎓 **Estudiantes UG**: Consulta con tu catedrático
- 🐛 **Reportar bugs**: [GitHub Issues](../../issues)
- 📖 **Documentación completa**: [Ver Wiki](../../wiki)

---

¡Felicidades! Tu ESP32 está lista para comenzar a trabajar con LabVIEW. 🎉
