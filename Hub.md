# TLG Instrument Manager

[English](./Hub_English)

**TLG Instrument Manager** es una ventana en Python que convierte la placa con el firmware de TLG en un conjunto de instrumentos virtuales, sin necesidad de LabVIEW. Se abre con `scripts\Hub.bat` (ver [Herramientas de escritorio](./Herramientas)).

## Conectar

1. Conecta la placa por USB.
2. En la ventana del TLG Instrument Manager elige el **puerto** y presiona **Conectar**. La placa se reinicia al abrir el puerto y tarda unos 2 s.
3. El TLG Instrument Manager lee la identidad de la placa (comando `EF`) y muestra la placa, la variante, la versión y el Vref.
4. Abre un instrumento. Cada instrumento se habilita solo si la placa tiene lo que necesita. Por ejemplo, el generador pide una salida analógica o un PWM, y el Bode pide una salida y dos entradas analógicas.

Sin placa se elige **Simulador** en la lista de puertos.

Los instrumentos se pueden tener abiertos varios a la vez. El muestreo se reparte entre ellos.

## Instrumentos

| Instrumento | Qué hace |
|---|---|
| **DMM** | Multímetro de una punta sobre una entrada analógica. Mide voltaje como promedio de N muestras, resistencia con un divisor y una resistencia de referencia, y continuidad con un pitido si la resistencia baja de un umbral. El botón Null resta la lectura actual |
| **Scope** | Osciloscopio de 2 canales con disparo inmediato o por flanco, acoplamiento AC y factor de sonda. Está pensado para señales de hasta unos 20 a 30 Hz |
| **FGEN** | Generador de funciones sobre el DAC o un PWM con senoidal, triangular, cuadrada y diente de sierra, y un modo de barrido de frecuencia. Puede mandar la onda punto por punto desde la PC o dejar que la placa la genere sola con el generador del firmware, que solo existe en la ESP32 Wrover |
| **PWM** | Hasta tres salidas PWM con ciclo de trabajo de 0 a 100 %, en pasos de 8 bits. La frecuencia la define el firmware y no se mide aquí |
| **VPS** | Fuente variable con dos salidas de tensión fija, por DAC o por PWM de 8 bits. El PWM necesita un filtro RC |
| **Bode** | Respuesta en frecuencia de un circuito. En cada frecuencia genera una senoidal y compara la entrada con la salida para sacar la magnitud y la fase. El límite es de unos 20 Hz, por lo que conviene usar RC grandes |
| **DigIn** | Lee las entradas digitales y las muestra en binario, decimal y hexadecimal |
| **DigOut** | Escribe las salidas digitales con interruptores en modo Manual o con patrones, rampa binaria, alternado 1010 y 0101, y caminar un 1 |

## Capturas

Capturas del TLG Instrument Manager conectado al simulador.

La ventana principal, con el puerto, la identidad de la placa y los instrumentos.

<p align="center"><img alt="Ventana principal del TLG Instrument Manager" src="./imgs/herramientas/hub_principal.png" /></p>

**DMM**, multímetro.

<p align="center"><img alt="DMM" src="./imgs/herramientas/hub_dmm.png" /></p>

**Scope**, osciloscopio de 2 canales.

<p align="center"><img alt="Scope" src="./imgs/herramientas/hub_scope.png" /></p>

**FGEN**, generador de funciones.

<p align="center"><img alt="FGEN" src="./imgs/herramientas/hub_fgen.png" /></p>

**VPS**, fuente variable.

<p align="center"><img alt="VPS" src="./imgs/herramientas/hub_vps.png" /></p>

**PWM**, salidas PWM.

<p align="center"><img alt="PWM" src="./imgs/herramientas/hub_pwm.png" /></p>

**Bode**, respuesta en frecuencia.

<p align="center"><img alt="Bode" src="./imgs/herramientas/hub_bode.png" /></p>

**DigIn**, entradas digitales.

<p align="center"><img alt="DigIn" src="./imgs/herramientas/hub_digin.png" /></p>

**DigOut**, salidas digitales.

<p align="center"><img alt="DigOut" src="./imgs/herramientas/hub_digout.png" /></p>

## Calibración

La placa devuelve cuentas del ADC (0 a 4095, o 0 a 1023 en Uno y Nano), y el TLG Instrument Manager las convierte a voltios con el Vref de la placa. Para mejorar la exactitud hay tres ventanas de calibración.

| Ventana | Qué calibra |
|---|---|
| **Cal** | El Vref real de la tarjeta, la Rref real del óhmetro y la ganancia y el offset de un canal AI con dos puntos medidos con un multímetro |
| **CalΩ** | El óhmetro, con resistencias conocidas |
| **CalV** | El factor real del divisor de entrada de un canal. Antes de usarla hay que verificar el divisor con un multímetro, porque un divisor mal armado puede dañar la tarjeta |

La calibración se guarda por placa en el archivo `.cal_mod.json` de la carpeta del usuario. Aplica solo a las lecturas del TLG Instrument Manager y no cambia el firmware.

Las tres ventanas de calibración:

<p align="center"><img alt="cal" src="./imgs/herramientas/hub_cal.png" /></p>
<p align="center"><img alt="calohm" src="./imgs/herramientas/hub_calohm.png" /></p>
<p align="center"><img alt="caldiv" src="./imgs/herramientas/hub_caldiv.png" /></p>

## Entradas y esquemas de acondicionamiento

Las entradas analógicas aceptan de 0 V a Vref, que es 3.3 V en ESP32 y Nucleo y 5 V en Uno y Nano. Nunca se debe aplicar más voltaje ni voltajes negativos, hay que usar un divisor o un acondicionamiento. En `docs\ltspice` hay esquemas en LTspice para 3.3 V y 5 V de un voltímetro DC, un óhmetro, un DAC por PWM con filtro RC y un analizador de Bode.

## Límites

- El muestreo viaja por USB serie y alcanza unos cientos de muestras por segundo, repartidas entre los instrumentos abiertos.
- Los números de rendimiento son estimaciones de diseño y todavía no están caracterizados. No son una especificación.
- Solo se ha verificado con la ESP32 Wrover. Ver [Herramientas de escritorio](./Herramientas).
