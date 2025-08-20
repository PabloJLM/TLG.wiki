# Bienvenido a la wiki de **LV_ESP32**

<p align="right">
Read this wiki in: [Español](./Home) | [English](./Home-English)
</p>

<img width="800" height="logo" alt="Blanco_Logo-Galileo-sin-slogan" src="https://github.com/user-attachments/assets/c260e632-a7f7-4077-ad2b-2ebe3b6a005c" />

## ¿Qué es LV_ESP32?
Es un framework educativo diseñado para establecer la comunicación entre **LabVIEW** y una placa ESP32 permitiendo ejecutar diferentes funciones útiles en la *instrumentación virtual* permitiendo interactuar con pines digitales, PWM, ADC, comunicación serial y periféricos.

Su propósito es facilitar el aprendizaje de sistemas embebidos y paneles de instrumentación con ESP32 usando la interfaz grafica de **LabVIEW**

***
## Funciones principales
- Entradas y salidas digitales (Read/Write Digital).  
- PWM para control de motores, servos o LEDs.  
- Lecturas analógicas (ADC).  
- Salidas analógicas (DAC).
***
## Funciones avanzadas
- Control de arreglo de NeoPixel.  
- Control de NeoPixel individuales.  
- Generacion de reportes TDMS.  
- Lectura de reportes TDMS.
- Lectura de acelerometro analogico tipo ADXL335.
- Generador de Funciones.  
- Suscripcion a MQTT
- Publicacion a MQTT
***
## Instalación
Existen 2 metodos: instalacion Local e instalacion Online 
### Instalacion Online
1. Instala labview version 2025 Q1 o superior:
- [Descarga LabView](https://www.ni.com/es/support/downloads/software-products/download.labview.html)
2. Instala VI Package Manager:
- [JKI VI Package Manager](https://www.ni.com/es/support/downloads/tools-network/download.jki-vi-package-manager.html)
3. Abre VI Package Manager (VIPM)
4. Selecciona la version de Labview para la que se quiere instalar el paquete
5. Busca LV_ESP32 en el buscador
6. Selecciona el paquete LV_ESP32 y doble click
7. Presiona instalar
8. Reinicia tu computadora (Opcional)
9. Verifica la instalacion abriendo un ejemplo

### Instalacion Local 
1. Instala labview version 2025 Q1 o superior:
- [Descarga LabView](https://www.ni.com/es/support/downloads/software-products/download.labview.html)
2. Instala VI Package Manager:
- [JKI VI Package Manager](https://www.ni.com/es/support/downloads/tools-network/download.jki-vi-package-manager.html)
3. Descarga el paquete desde el repositorio de Github
4. Abre VI Package Manager (VIPM)
5. Presiona *File* y luego *Open Package File(s)*
6. Selecciona el paquete que descargaste anteriormente 
7. Selecciona *Add To Library & Install*
8. Reinicia tu computadora (Opcional)
9. Verifica la instalacion abriendo un ejemplo
***
## Documentación
Secciones Disponibles:
- [Hardware compatible](./Hardware_compatible) <!--Poner las esp32 de la U y su pinout igual con las que ya probe xd-->
- [Configuración de Hardware](./Configuración-de-Hardware) <!--Aca mencionar lo de uso de Galiot y tablas de canales y pines para las esp32 de la U-->
- [Comunicación LabVIEW ↔ ESP32](./Comunicación-LabVIEW-ESP32)<!--Explicar como funciona la trama-->
- [Funciones Disponibles](./Funciones-Disponibles)<!--Poner las funciones con su descripcion xd-->
- [Ejemplos](./Ejemplos)<!--Ejemplos basicos puntuales-->
- [Preguntas Frecuentes (FAQ)](./FAQ)<!--FAQ alch no se que poner-->
***
## Autoría
- **Pablo Jose Lopez Mazariegos**  
  Responsable del diseño, desarrollo y programación principal en LabVIEW y ESP32.  

- **Ing. Amílcar Veliz**  
  Colaborador en la documentación técnica y en el diseño de los diagramas en LabVIEW.  

- **Universidad Galileo**  
  Institución que brindó apoyo académico y recursos para la realización de este Framework.  
***
## Licencia

Este proyecto se distribuye bajo la licencia **MIT**, lo que permite su uso, modificación y distribución con fines educativos y personales, siempre que se mantenga el crédito a los autores originales.  

© 2025 Pablo Jose López Mazariegos
