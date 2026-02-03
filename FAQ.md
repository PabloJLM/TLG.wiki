# Preguntas Frecuentes (FAQ)

Esta sección responde las preguntas más comunes sobre el framework LV_ESP32.

---

## General

### ¿Qué es LV_ESP32?

LV_ESP32 es un framework educativo diseñado para facilitar la comunicación entre LabVIEW y placas ESP32. Permite ejecutar funciones de instrumentación virtual como control de pines digitales, PWM, ADC, DAC, y periféricos como servos, NeoPixels y pantallas LCD I2C.

### ¿Para qué nivel de usuario está diseñado?

LV_ESP32 está diseñado principalmente para:
- Estudiantes de ingeniería aprendiendo instrumentación virtual
- Personas con conocimientos básicos de LabVIEW
- Usuarios que desean prototipar proyectos rápidamente sin programar el ESP32 directamente

### ¿Es gratuito?

Sí, LV_ESP32 se distribuye bajo licencia MIT, lo que permite su uso, modificación y distribución gratuita con fines educativos y personales.

---

## Hardware

### ¿Qué placas ESP32 son compatibles?

**Altamente recomendadas**:
- ESP32-WROOM (todas las variantes)
- ESP32-WROVER (todas las variantes)
- Cualquier placa que use el core `esp32:esp32:esp32` de Arduino

**Probadas exitosamente**:
- ESP32 Dev Module genérico
- NodeMCU ESP32
- ESP32-S3 DevKitC-1

**No recomendadas** (pueden presentar problemas de compatibilidad):
- ESP32-C3 (arquitectura RISC-V diferente)
- ESP32-S2 (limitaciones de pines)
- Placas con cores diferentes al oficial de Espressif

### ¿Por qué es importante usar ESP32-WROOM o WROVER?

Estas series utilizan el core estándar `esp32:esp32:esp32` de Arduino/Espressif, que es el que el firmware LV_ESP32 está diseñado para usar. Otras variantes pueden tener:
- Arquitecturas de CPU diferentes
- Distribución de pines diferente
- Bibliotecas incompatibles
- Problemas con periféricos específicos

### ¿Qué cable USB necesito?

Necesitas un **cable USB de datos**, no solo de carga. Muchos cables económicos solo tienen conexiones de alimentación y no funcionarán para programar la ESP32.

**Cómo verificar**:
- Si puedes transferir archivos entre tu teléfono y PC con el cable, es de datos
- Los cables de carga generalmente son más delgados y económicos

### ¿Necesito instalar drivers adicionales?

En la mayoría de los casos, **no**. Windows 10/11 instala automáticamente los drivers. Sin embargo, si no se detecta tu placa, necesitarás instalar:
- **Driver CH340**: Para placas con chip CH340G/CH340C
- **Driver CP2102**: Para placas con chip CP2102

Puedes descargarlos desde:
- [Driver CH340](https://sparks.gogo.co.nz/ch340.html)
- [Driver CP2102](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

---

## Software

### ¿Qué versión de LabVIEW necesito?

**Versión mínima**: LabVIEW 2025 Q1

**Recomendada**: La versión más reciente disponible

**No compatible**:
- LabVIEW Community Edition (limitaciones de VI Package Manager)
- Versiones anteriores a 2025 Q1

### ¿Puedo usar LabVIEW Community Edition?

Actualmente, **no se ha probado exhaustivamente** con Community Edition. Se recomienda usar LabVIEW completo o la versión de estudiante proporcionada por universidades.

### ¿Necesito conocimientos de Arduino o C++?

**No**. Uno de los objetivos principales de LV_ESP32 es que puedas trabajar con ESP32 sin necesidad de programar en C++. Todo se maneja desde LabVIEW mediante VIs gráficos.

### ¿Puedo modificar el firmware del ESP32?

Sí, el firmware es open source. Sin embargo:
- ⚠️ Modificarlo puede romper la compatibilidad con los VIs de LabVIEW
- 📚 Se recomienda conocer Arduino/ESP32 antes de modificarlo
- 🔄 Siempre mantén un respaldo del firmware original

---

## Instalación

### No puedo encontrar LV_ESP32 en VIPM

**Soluciones**:
1. **Verifica tu conexión a internet**: VIPM necesita acceso online para el método de instalación online
2. **Actualiza VIPM**: Asegúrate de tener la última versión
3. **Instalación local**: Descarga el archivo `.vip` desde GitHub e instálalo manualmente
4. **Verifica la versión de LabVIEW**: Debe ser 2025 Q1 o superior

### La instalación se detiene o falla

**Causas comunes**:
- Antivirus bloqueando la instalación
- Permisos insuficientes (ejecuta VIPM como administrador)
- LabVIEW abierto durante la instalación (ciérralo)
- Espacio insuficiente en disco

---

## Uso y Funcionalidad

### ¿Por qué no funciona WiFi/MQTT?

En la versión actual (2.0.0.1, enero 2026), las funciones de WiFi y MQTT están **temporalmente deshabilitadas** debido a problemas con el compilador. Esta es una limitación conocida y se está trabajando en solucionarla.

### ¿Puedo controlar múltiples ESP32 desde un mismo VI?

Sí, pero debes:
1. Abrir una conexión separada para cada ESP32 (cada una en su puerto COM)
2. Mantener referencias de conexión separadas
3. Cerrar adecuadamente cada conexión al finalizar

### ¿Cuál es la velocidad máxima de comunicación?

La velocidad de baudios está configurada en **115200**. Esta es la velocidad estándar y proporciona un buen balance entre confiabilidad y velocidad.

Para aplicaciones en tiempo real críticas:
- Considera que hay latencia inherente en USB y LabVIEW
- La frecuencia práctica máxima de lectura es ~100-500 Hz
- Para aplicaciones más rápidas, considera procesamiento local en ESP32

### ¿Puedo leer múltiples sensores simultáneamente?

Técnicamente las lecturas son **secuenciales**, no simultáneas. El ESP32 procesa un comando a la vez. Para múltiples sensores:
- Usa un loop en LabVIEW para leer cada sensor
- La velocidad dependerá del número de sensores y la velocidad del loop
- Para sincronización precisa, considera implementar lecturas batch en el firmware

### ¿Los NeoPixels funcionan con cualquier pin?

Teóricamente sí, pero:
- En el firmware actual, el **pin está predefinido como pin 25**
- El **número de LEDs está fijo en 3**
- Para modificar esto, debes editar el firmware y recompilarlo

---

## Problemas Comunes

### "Error de timeout" al ejecutar un VI

**Causas y soluciones**:
1. **Puerto COM incorrecto**: Verifica en el Administrador de dispositivos de Windows
2. **Firmware no cargado**: Ejecuta el proceso de instalación nuevamente
3. **Cable USB defectuoso**: Prueba con otro cable
4. **Otro programa usando el puerto**: Cierra Arduino IDE, monitor serial, etc.
5. **Timeout muy corto**: Aumenta el timeout en el VI (mínimo 1000 ms recomendado)

### Los valores del ADC parecen ruidosos o inestables

**Soluciones**:
1. **Agrega filtrado en LabVIEW**: Usa promedio móvil o filtros
2. **Agrega un capacitor**: 0.1µF entre el pin ADC y GND
3. **Evita cables largos**: Los cables largos actúan como antenas de ruido
4. **Usa referencias de voltaje estables**: Evita alimentar sensores desde pines del ESP32

### El servo se mueve erráticamente

**Causas comunes**:
1. **Alimentación insuficiente**: Los servos no deben alimentarse directamente del ESP32
   - Usa una fuente externa de 5V con GND común
2. **Ángulos fuera de rango**: Verifica que el ángulo esté entre 0-210°
3. **Comandos muy rápidos**: Agrega delays entre cambios de posición

### La pantalla LCD I2C no muestra nada

**Pasos de diagnóstico**:
1. **Verifica la dirección I2C**: Usa un escáner I2C (generalmente 0x27 o 0x3F)
2. **Verifica las conexiones**: SDA y SCL deben estar correctos
3. **Ajusta el contraste**: Muchas LCDs tienen un potenciómetro de contraste
4. **Verifica el backlight**: Debe encenderse automáticamente

### ¿Cómo actualizo el firmware?

Simplemente repite el proceso de instalación:
1. Ve a **Tools → Config → Firmware_V2**
2. Selecciona el puerto COM
3. Presiona **Subir Firmware**

El nuevo firmware sobrescribirá el anterior.

---

## Desarrollo y Contribuciones

### ¿Puedo agregar mis propias funciones?

Sí, pero requiere:
1. Modificar el firmware ESP32 (Arduino/C++)
2. Crear los VIs correspondientes en LabVIEW
3. Documentar el protocolo de comunicación

### ¿Cómo reporto un bug?

1. **GitHub Issues**: [Crear un issue](../../issues)
2. **Email**: pablo.lopezmazariegos@galileo.edu
3. Incluye:
   - Versión de LabVIEW
   - Modelo de ESP32
   - Pasos para reproducir el error
   - Capturas de pantalla si es posible

### ¿Puedo contribuir al proyecto?

¡Absolutamente! Las contribuciones son bienvenidas:
- Nuevas funciones
- Corrección de bugs
- Mejoras en la documentación
- Ejemplos adicionales
- Traducciones

Contacta a pablo.lopezmazariegos@galileo.edu para coordinar.

---

## Soporte

### ¿Dónde puedo obtener ayuda?

**Estudiantes de Universidad Galileo**:
- Consulta primero con tu catedrático
- Email: pablo.lopezmazariegos@galileo.edu

**Otros usuarios**:
- Email: pablo.lopezmazariegos@galileo.edu
- GitHub Issues para bugs específicos
- Revisa primero esta FAQ y la documentación

### ¿Hay una comunidad de usuarios?

Actualmente el proyecto está en fase educativa dentro de Universidad Galileo. Se planea crear una comunidad más amplia en el futuro.

---

## Recursos Adicionales

### ¿Dónde encuentro más ejemplos?

- [Sección de Ejemplos](./Ejemplos)
- Carpeta de ejemplos en la instalación de VIPM
- **Tools → LV_ESP32 → Examples** en LabVIEW

### ¿Hay tutoriales en video?

Actualmente no hay tutoriales oficiales en video, pero están planificados para futuras versiones.

### ¿Puedo usar esto en proyectos comerciales?

Sí, la licencia MIT lo permite. Sin embargo:
- Mantén el crédito a los autores originales
- El proyecto se proporciona "tal cual" sin garantías
- Para uso comercial crítico, considera contratar soporte profesional

---

**¿No encontraste tu respuesta?**  
📧 Contacta a: pablo.lopezmazariegos@galileo.edu
