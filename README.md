# Adquisición de señal PPG - PDS I - UNP

Proyecto final del curso **Procesamiento Digital de Señales I** (semestre 2026-II), Universidad Nacional de Piura (UNP), Facultad de Ciencias, Escuela Profesional de Ingeniería Electrónica y Telecomunicaciones.

**Docente:** Ing. Roosevelt Yonatan Carmen Aguirre

**Integrantes**

- CHACHAPOYAS ALARCON DANIEL FERNANDO
- FARFAN NIMA MARICIELO DE LOS ANGELES
- RIPA FALLA JUAN MARIANO
- VILLEGAS SANCHEZ ERICK ADRIAN

## 1. Descripción general

El proyecto implementa un sistema de adquisición fotopletismográfica (PPG) por transmisión infrarroja para visualizar los pulsos periféricos y estimar su frecuencia en latidos por minuto (BPM). La señal del fotodiodo se acondiciona en una PCB V2, se digitaliza con una NUCLEO-G474RE, se filtra mediante un IIR Butterworth y se transmite a LabVIEW por el puerto COM virtual del ST-LINK. LabVIEW presenta los datos originales y filtrados de forma individual y superpuesta, calcula la frecuencia del pulso en tiempo real y permite analizar el espectro y comparar filtros digitales FIR e IIR.

### Arquitectura

    LED infrarrojo -> dedo -> fotodiodo SFH206
                             |
                             v
    TIA -> acoplamiento AC -> pasabajas Sallen-Key -> inversor ajustable
                             |
                             v
    ADC1 (PA0) <- disparo TIM2 a 200 Hz
         |
         +--> muestra ADC original
         |
         +--> IIR Butterworth de orden 2
                   |
                   v
    LPUART1 (PA2/PA3, 115200 bit/s) -> ST-LINK VCP -> LabVIEW
                                                         |
                                    Señal PPG, FFT, FIR/IIR y BPM

## 2. Hardware de acondicionamiento de señal

El prototipo utiliza una pinza óptica de transmisión, un LED infrarrojo de aproximadamente 940 nm y un fotodiodo PIN SFH206. El LED se alimenta a 3,3 V con una resistencia serie de 220 ohmios. La PCB incorpora amplificadores operacionales MCP6002 de alimentación simple.

| Etapa | Función y valores principales |
| --- | --- |
| Referencia | Divisor 10 kΩ + 10 kΩ, desacoplado y seguido por un operacional. Vref nominal = 1,65 V; valor experimental = 1,663 V. |
| TIA | Convierte la fotocorriente en tensión con RF = 100 kΩ y CF = 100 pF. El fotodiodo opera en polarización inversa. |
| Acoplamiento AC | C4 = 10 µF y R2 = 330 kΩ. Elimina la componente continua asociada a la iluminación y al nivel basal. |
| Sallen-Key pasabajas | R3 = R4 = 75 kΩ, C5 = 100 nF y C6 = 220 nF. La respuesta analógica combinada calculada presenta cortes aproximados de 0,049 y 14,83 Hz. |
| Ganancia final | Amplificador inversor referenciado a Vref con R9 = R10 = 1 kΩ y potenciómetro RV1 de 100 kΩ. |
| Interfaz ADC | R11 = 1 kΩ y C10 = 10 nF en el nodo Vout. |

La carpeta [ACONDICIONAMIENTO_V2](ACONDICIONAMIENTO_V2/) contiene el proyecto de KiCad y el diseño de la PCB. El archivo de esquemático `.kicad_sch` queda pendiente de incorporar. Para consultar el circuito de simulación, abre el proyecto de Proteus incluido.

### Conexión con la NUCLEO-G474RE

| Terminal | Conexión |
| --- | --- |
| Vout de la PCB | PA0 (A0), ADC1_IN1 |
| GND de la PCB | GND de la NUCLEO (referencia común) |
| PA2 (LPUART1_TX) y PA3 (LPUART1_RX) | Conexión interna al puerto virtual ST-LINK |
| USB ST-LINK | Computadora para programación, alimentación de la NUCLEO y comunicación serial |

La placa analógica conserva su alimentación propia de 3,3 V. Verificar la referencia y la tensión de Vout antes de conectar PA0. Mantener Vout dentro del intervalo de 0 a VREF+ del ADC y compartir GND entre ambas placas.

### Simulación en Proteus

Abrir `ACONDICIONAMIENTO_V2/ACONDICIONAMIENTO_V3.pdsprj` con Proteus Professional. La prueba senoidal del acondicionamiento se realizó con un generador VSM de 1,20 Hz, 200 mVpp y offset de 0 V, conectado al nodo inversor del TIA a través de una resistencia de 2 MΩ. La frecuencia de excitación equivale a 72 ciclos por minuto. Ejecutar la simulación y observar la respuesta temporal en el osciloscopio virtual. El proyecto de Proteus documenta la excitación eléctrica de las etapas, mientras que la PCB física permite probar la captación óptica real.

## 3. Firmware STM32G474RE

El proyecto de STM32CubeIDE está en `PPG_NUCLEO_G474RE/`. Contiene el archivo de configuración CubeMX (.ioc), las fuentes C, los encabezados, el código de arranque, los linker scripts y los controladores HAL, CMSIS y BSP usados por el proyecto.

### Configuración

| Parámetro | Valor |
| --- | --- |
| Microcontrolador | STM32G474RE, Cortex-M4 |
| Oscilador interno HSI | 16 MHz |
| PLL | M = 4, N = 85, R = 2 |
| SYSCLK / HCLK / reloj TIM2 | 170 MHz |
| ADC1 | Canal 1, resolución de 12 bits, alineación derecha |
| Prescaler ADC | Reloj síncrono dividido entre 4 |
| Tiempo de muestreo ADC | 92,5 ciclos |
| TIM2 | PSC = 16999, ARR = 49, TRGO = Update Event |
| Cadencia nominal | 200 Hz (5 ms por muestra) |
| LPUART1 | 115200 baudios, 8 bits, sin paridad, 1 bit de parada, sin control de flujo |

La frecuencia de muestreo proviene de TIM2:

    Fs = 170000000 / ((16999 + 1) * (49 + 1)) = 200 Hz
    Ts = 1 / Fs = 5 ms

El firmware calibra ADC1, inicia la conversión por disparo externo y arranca TIM2. El bucle principal espera cada conversión, lee el código ADC, lo filtra y transmite ambos valores. La función `PPG_IIR_Filter` conserva dos estados de entrada y dos de salida en coma flotante; el redondeo se efectúa al formar el mensaje serial.

### Filtro implementado

IIR Butterworth pasabajas de segundo orden, con Fs = 200 Hz y frecuencia de corte de 10 Hz. Los coeficientes empleados son:

    b0 =  0.0200833656
    b1 =  0.0401667311
    b2 =  0.0200833656
    a0 =  1.0
    a1 = -1.5610180758
    a2 =  0.6413515381

La ecuación en diferencias es:

    y[n] = b0*x[n] + b1*x[n-1] + b2*x[n-2]
                    - a1*y[n-1] - a2*y[n-2]

El archivo principal es `PPG_NUCLEO_G474RE/Core/Src/main.c`.

### Protocolo serial

Cada muestra se transmite como dos enteros decimales separados por una coma y terminados con LF (salto de línea):

    1972,1883\n

El primer valor corresponde al ADC original y el segundo a la salida del IIR. La transmisión de pares permite visualizar ambas señales correspondientes al mismo disparo.

## 4. Aplicación en PC (LabVIEW)

El VI final es `LABVIEW/PPG_Adquisicion2.vi`. La aplicación interpreta los dos valores mediante Scan From String (`%d,%d`) con VISA Configure Serial Port, VISA Read y VISA Close.

- Gráfica individual de PPG original.
- Gráfica individual de PPG filtrada por el IIR del microcontrolador.
- Comparación temporal de ambas señales en tiempo real.
- Detección de picos en la señal IIR centrada y cálculo de BPM.
- Análisis por bloques del historial con FFT, FIR de 51 coeficientes con ventana Hamming e IIR Butterworth de segundo orden, ambos con frecuencia de diseño de 10 Hz.
- Comparación temporal y espectral de las tres señales originales y filtradas.

Para la estimación de BPM se resta la media móvil de 200 muestras, se evalúan máximos con Peak Detector PtByPt (umbral inicial de 15 códigos y anchura de 51 muestras) y se utiliza la diferencia de índices entre crestas. El cálculo se actualiza dentro de la estructura Case cuando se cumplen las condiciones del detector y de intervalo configuradas (60 a 400 muestras).

    BPM = 60 * Fs / delta_n = 12000 / delta_n

El archivo `LABVIEW/PPG_Adquisicion.vi` corresponde a una versión previa de la aplicación, incluida como antecedente del desarrollo. Para ejecutar la versión final se debe abrir PPG_Adquisicion2.vi.

### Registros experimentales y resultados

En `LABVIEW/` se incluyen las exportaciones de las muestras originales y filtradas, y las comparaciones de LabVIEW.

| Prueba | Resultado |
| --- | --- |
| Muestreo | Nominal 200 Hz; tasa medida de recepción con IIR: 200,50 Hz. |
| Interferencia dominante | Pico próximo a 60 Hz en el espectro original. |
| FIR (51 coeficientes) | Atenuación experimental de 61,14 dB en la banda de 60 Hz; SNR estimada 40,23 dB; retardo de grupo 125 ms. |
| IIR (orden 2) | Atenuación experimental de 37,46 dB en la banda de 60 Hz; SNR estimada 33,58 dB; retardo experimental 23,55 ms. |
| Estimación sobre registro previo | 68,30 BPM por intervalos y 67,93 BPM por análisis espectral. |
| Ejecución en tiempo real | Lecturas observadas de 100 BPM y 111,11 BPM en dos instantes distintos. |

Los resultados justifican la selección del IIR para la implementación embebida por su menor retardo y costo de operaciones. La prueba de BPM confirma el funcionamiento del indicador; no se efectuó una validación de exactitud frente a un instrumento clínico de referencia.

## 5. Requisitos de reproducibilidad

### Herramientas utilizadas

| Software o dependencia | Versión usada |
| --- | --- |
| KiCad | 10.0.6 |
| Proteus Professional | 8.17 |
| STM32CubeMX | 6.19.0 |
| STM32CubeIDE | 2.2.0 |
| STM32Cube FW G4 | V1.6.3 (HAL, CMSIS y BSP) |
| GNU Tools for STM32 | 14.3.rel1 |
| STM32CubeProgrammer | 2.23.0 |
| LabVIEW Community 64 bits | 2026 Q3 Patch 3 |
| NI-VISA Runtime | 26.5.0 |
| Interfaz de depuración | ST-LINK y su puerto COM virtual |

Los instaladores y herramientas deben obtenerse de sus distribuidores oficiales. Se incluyen las fuentes de los controladores STM32 utilizados y sus avisos de licencia.

### Reproducción

1. Consultar el circuito en Proteus y el diseño de la PCB en KiCad para reproducir el acondicionamiento V2. Verificar la alimentación, Vref y Vout.
2. Abrir el proyecto de Proteus e iniciar la simulación del acondicionamiento.
3. En STM32CubeIDE, importar el proyecto existente desde `PPG_NUCLEO_G474RE/` mediante File > Import > General > Existing Projects into Workspace.
4. Compilar el proyecto para la NUCLEO-G474RE y programarla por USB ST-LINK mediante Run o Debug. El proyecto ya incluye el firmware final. Si se regenera desde CubeMX, verificar que `hlpuart1.Init.BaudRate` permanezca en 115200 y que se mantengan las secciones USER CODE.
5. Conectar Vout a PA0 y GND común con la PCB. En la computadora, comprobar el puerto COM asignado al ST-LINK.
6. Abrir `LABVIEW/PPG_Adquisicion2.vi` con LabVIEW y NI-VISA instalados. Seleccionar el COM correspondiente (COM5 en las pruebas originales) y ejecutar el VI. No abrir simultáneamente otro programa que use el mismo puerto.
7. Colocar el dedo entre el emisor y el fotodiodo, observar las gráficas original y filtrada y esperar detecciones válidas sucesivas para comprobar BPM.
8. Detener la adquisición para calcular la FFT y la comparación FIR/IIR a partir del historial; las exportaciones provistas permiten revisar los resultados previos.

## 6. Estructura del repositorio

    README.md
    .gitignore
    ACONDICIONAMIENTO_V2/
        ACONDICIONAMIENTO_V3.pdsprj
        ACONDICIONAMIENTO_V2.kicad_pro
        ACONDICIONAMIENTO_V2.kicad_pcb
    PPG_NUCLEO_G474RE/
        PPG_NUCLEO_G474RE.ioc
        .project / .cproject / .mxproject
        .settings/
        Core/
        Drivers/
        STM32G474RETX_FLASH.ld
        STM32G474RETX_RAM.ld
        Licencias_STM32CubeG4.md
    LABVIEW/
        PPG_Adquisicion2.vi
        PPG_Adquisicion.vi
        PPS_Orig.txt
        FIR.txt
        IIR.txt
        Comparación_temporal.txt
        Comparación_espectral.txt
        Esprecto_FFT_PPS_Orig.txt

El informe final en PDF se entrega por separado mediante el medio indicado por el docente. Este repositorio contiene los archivos técnicos editables y los registros de la prueba.


