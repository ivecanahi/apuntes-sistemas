# Parte 2 · Decibelios, sensor LM35 y pantallas LCD

> **Miércoles 25/11/2026** · Semana 5 · Unidad 2  
> Sistemas Digitales · Carrera de Computación · UNL · Ing. Luis Sinche Cueva  
> **Objetivo:** entender qué es un decibelio y cómo se usa en la atenuación del ADC del ESP32, leer la temperatura con el LM35 y conocer cómo está hecha una pantalla LCD 16x2.  
> **Lo usaremos en:** la práctica del viernes, un monitor de temperatura con LM35 que muestra los datos en la LCD.

---

## Índice

1. [Repaso: la cadena del sensor a la pantalla](#1-repaso-la-cadena-del-sensor-a-la-pantalla)
2. [Decibelios (dB)](#2-decibelios-db)
3. [Atenuación del ADC del ESP32](#3-atenuación-del-adc-del-esp32)
4. [El sensor LM35](#4-el-sensor-lm35)
5. [Del voltaje a la lectura del ADC (ejemplos resueltos)](#5-del-voltaje-a-la-lectura-del-adc-ejemplos-resueltos)
6. [Pantallas LCD 16x2](#6-pantallas-lcd-16x2)
7. [Ejercicios de repaso](#7-ejercicios-de-repaso)
8. [Resumen](#resumen)

---

## 1. Repaso: la cadena del sensor a la pantalla

```mermaid
flowchart LR
    A["Sensor<br/>LM35: °C → mV"] --> B["Atenuador<br/>0 / 2,5 / 6 / 11 dB"]
    B --> C["ADC 12 bits<br/>mV → 0…4095"]
    C --> D["Código<br/>escala, filtra, decide"]
    D --> E["Salida<br/>LCD 16x2"]
```

| Etapa | Entra | Sale | Tema de hoy |
|---|---|---|---|
| Sensor | Temperatura (°C) | Voltaje (mV) | LM35 |
| Atenuador | Voltaje del sensor | Voltaje "achicado" | Decibelios |
| ADC | Voltaje | Número de 0 a 4095 | Resolución y rango |
| Código | Número | Temperatura en °C | Escalar |
| Salida | Texto | Lo que se ve | LCD 16x2 |

Hasta ahora la salida era un LED o el **Monitor Serie**, pero el Monitor Serie necesita una computadora. **Con la LCD el ESP32 tiene su propia pantalla.**

---

## 2. Decibelios (dB)

### Definición

Un **decibelio (dB)** es una **unidad logarítmica** que mide la **proporción entre dos magnitudes del mismo tipo**: potencia, voltaje, intensidad o presión del sonido.

> En otras palabras: sirve para **comparar algo con algo** dentro de la **misma magnitud** o contexto. No es una cantidad absoluta, es una **relación** (un "cuántas veces más grande o más pequeño").

- El nombre viene del **belio (B)**, en honor a Alexander Graham Bell.
- 1 belio es demasiado grande para el uso diario, así que se usa la décima parte: **deci**belio (1 B = 10 dB).

### Fórmulas

| Si comparamos… | Fórmula | Por qué ese número |
|---|---|---|
| **Potencias** (P) | dB = **10** · log₁₀(P₂ / P₁) | Definición directa |
| **Voltajes o amplitudes** (V) | dB = **20** · log₁₀(V₂ / V₁) | La potencia depende de V², y log(V²) = 2·log(V) |

```math
G_{dB} = 20 \cdot \log_{10}\left(\frac{V_2}{V_1}\right)
\qquad\Longleftrightarrow\qquad
\frac{V_2}{V_1} = 10^{\,G_{dB}/20}
```

### Signo del resultado

| Resultado | Significado | Ejemplo |
|:---:|---|---|
| **+ dB** | **Ganancia**: la señal crece | Un amplificador de +20 dB multiplica el voltaje × 10 |
| **0 dB** | **Igual**: relación 1:1 | Entrada y salida idénticas |
| **− dB** | **Atenuación**: la señal se achica | −6 dB deja la mitad del voltaje |

> **Ojo:** **0 dB no significa "nada" ni "silencio"**: significa que las dos magnitudes son **iguales**.

### ¿Por qué usar una escala logarítmica?

1. **Comprime números enormes:** pasar de × 1 a × 1 000 000 en potencia es solo de 0 a 60 dB.
2. **Convierte multiplicaciones en sumas:** dos etapas de +10 dB y +6 dB dan **+16 dB** en total, sin multiplicar.
3. **Se parece a cómo oímos:** el oído humano percibe el volumen de forma logarítmica.

### Tabla para memorizar

| dB | Relación de **voltaje** | Relación de **potencia** |
|:---:|:---:|:---:|
| 0 dB | × 1 | × 1 |
| 3 dB | × 1,41 | × 2 |
| 6 dB | × 2 | × 4 |
| 10 dB | × 3,16 | × 10 |
| 20 dB | × 10 | × 100 |
| 40 dB | × 100 | × 10 000 |
| −6 dB | × 0,5 | × 0,25 |
| −20 dB | × 0,1 | × 0,01 |

### Figura: la escala de dB es una "regla" que crece por multiplicación

```text
Voltaje:   ×1      ×2      ×4      ×10           ×100
           |-------|-------|-------|-------------|
dB:        0       6       12      20            40
           └ cada +6 dB, el voltaje se duplica ┘
```

### Ejemplo cotidiano: el sonido

En sonido, la referencia (0 dB) es el sonido más débil que puede oír una persona.

| Sonido | Nivel aproximado |
|---|:---:|
| Umbral de audición | 0 dB |
| Susurro | 30 dB |
| Conversación normal | 60 dB |
| Tráfico intenso | 85 dB |
| Concierto / discoteca | 110 dB |
| Umbral de dolor | 130 dB |

> Cada **+10 dB** de sonido es **10 veces** más potencia, aunque el oído lo perciba como "el doble de fuerte".

### ¿Y qué tiene que ver con el ESP32?

El ADC del ESP32 trae un **atenuador** interno, y su intensidad se expresa **en decibelios**: 0 dB, 2,5 dB, 6 dB y 11 dB. Es la misma idea: **cuántas veces se achica el voltaje** antes de medirlo.

---

## 3. Atenuación del ADC del ESP32

### La "regla" del ADC

| Arduino UNO | ESP32 |
|---|---|
| Se alimenta con 5 V | Se alimenta con 3,3 V |
| Su ADC usa esos **5 V** como regla | Su ADC usa una regla interna de **≈ 1,1 V** |
| Mide de 0 a 5 V | **Por sí solo** mide de 0 a 1,1 V |

> **Vref:** el largo de la regla del ADC. ¿Cómo mide entonces el ESP32 voltajes de hasta 3 V? → **con atenuación**.

### Atenuación: el "zoom" del ADC

```mermaid
flowchart LR
    A["Entrada<br/>voltaje del sensor"] --> B["Atenuador<br/>divisor interno: achica"]
    B --> C["ADC<br/>regla de ≈ 1,1 V"]
```

**Atenuar** = achicar la señal antes de medirla, para que "quepa" en la regla de 1,1 V.

| 0 dB = zoom cerca | 11 dB = zoom lejos |
|---|---|
| No achica (relación 1:1) | Achica ≈ **3,5 veces** (10^(11/20) ≈ 3,55) |
| Poco rango (hasta ≈ 1 V) | Mucho rango (hasta ≈ 3,1 V) |
| Escalones **finos** (más detalle) | Escalones **más grandes** (menos detalle) |

### Figura: el mismo ADC con distinto zoom

```text
           0 V                 1 V                 2 V                 3 V
           |-------------------|-------------------|-------------------|
 0 dB      [=====]  100–950 mV
 2,5 dB    [=======]  100–1250 mV
 6 dB       [==========]  150–1750 mV
 11 dB      [==========================================]  150–3100 mV

 Los 4096 escalones se reparten siempre en la barra [===]:
 barra corta → escalones finos · barra larga → escalones gruesos
```

### Los 4 rangos de atenuación del ESP32

| Atenuación (en el código) | Factor ≈ 10^(dB/20) | Rango confiable | LSB aproximado* |
|---|:---:|:---:|:---:|
| `ADC_0db` | × 1 | 100 a 950 mV | ≈ 0,27 mV |
| `ADC_2_5db` | × 1,33 | 100 a 1250 mV | ≈ 0,36 mV |
| `ADC_6db` | × 2 | 150 a 1750 mV | ≈ 0,54 mV |
| `ADC_11db` (**por defecto**) | × 3,55 | 150 a 3100 mV | ≈ 0,8 mV |

\* LSB ≈ (1100 mV × factor) ÷ 4096. Es un valor orientativo.

> **Ojo:** los rangos no se configuran a mano: los **midió Espressif**. Cerca de 0 V y cerca del máximo, el ADC es **impreciso**.

### ¿Qué atenuación elegir?

> **Regla:** la atenuación **más baja** que cubra el voltaje **máximo** del sensor.

| Señal | Voltaje máximo | Atenuación |
|---|:---:|:---:|
| LM35 en un aula (< 95 °C) | < 950 mV | **0 dB** |
| Señal que llega a 1,5 V | 1500 mV | 6 dB |
| Potenciómetro entre 3V3 y GND | 3300 mV | 11 dB |

### ¿Qué pasa si me equivoco?

| Error | Consecuencia |
|---|---|
| Atenuación **muy baja** (ej. 0 dB con una señal de 2 V) | El ADC **se satura**: marca 4095 todo el tiempo, no sirve |
| Atenuación **muy alta** (ej. 11 dB con el LM35) | Funciona, pero con escalones más gruesos y **lee mal bajo 15 °C** |

### En el código

```cpp
analogSetPinAttenuation(34, ADC_0db);   // solo para el pin 34
// analogSetAttenuation(ADC_11db);      // para todos los pines ADC
analogReadResolution(12);               // 12 bits: 0 a 4095 (es el valor por defecto)
```

---

## 4. El sensor LM35

### ¿Qué es?

El **LM35** es un sensor de temperatura de precisión (de Texas Instruments) que **convierte grados Celsius en milivoltios** de forma **lineal**. Es barato y fácil de conseguir: por eso es el que usaremos en el proyecto.

### La regla: 10 mV por cada grado

```math
V_{out} = 10\ \text{mV} \times T \qquad\Longleftrightarrow\qquad T = \frac{V_{out}\ (\text{mV})}{10}
```

| Temperatura | Salida |
|:---:|:---:|
| 1 °C | 10 mV |
| 2 °C | 20 mV |
| 20 °C | 200 mV |
| 25 °C | 250 mV |
| 100 °C | 1000 mV |
| 150 °C (máx.) | 1500 mV |

### Figura: la recta del LM35

```text
 mV
1500 |                                         *
     |                                    *
1000 |                          *
     |                  *
 500 |         *
 250 |    *
   0 +----+----+---------+---------+----------+---- °C
     0   25   50       100                   150
          pendiente = 10 mV / °C  (línea recta)
```

### Características

| Característica | Valor |
|---|---|
| Sensibilidad | **10 mV/°C** |
| Rango (conexión básica) | **2 °C a 150 °C** |
| Rango (con fuente negativa) | −55 °C a 150 °C |
| Exactitud | ≈ **0,5 °C** a 25 °C |
| Alimentación | **4 V a 30 V** |
| Consumo | ≈ 60 µA (casi no se calienta a sí mismo) |
| Encapsulado común | TO‑92 (como un transistor, 3 patas) |
| Calibración | Viene **ajustado de fábrica** en °C (no en Kelvin) |

### Conexión del LM35 al ESP32

```text
         ┌───────────┐
         │   LM35    │   ← cara plana hacia ti
         │  (TO-92)  │
         └─┬───┬───┬─┘
           │   │   │
          +Vs Vout GND
           │   │   │
           ▼   ▼   ▼
      VIN (5 V) GPIO34 GND
```

| Pin del LM35 | Va a | Nota |
|:---:|:---:|---|
| **+Vs** | **VIN (5 V)** | El LM35 necesita **mínimo 4 V**: con 3V3 da lecturas erráticas |
| **Vout** | **GPIO34** | Salida máxima 1,5 V a 150 °C; a 20 °C entrega 0,2 V. **El pin del ESP32 está seguro** |
| **GND** | **GND** | Tierra común con el ESP32 |

> **Ojo:** **si se conecta al revés, se calienta: desconectar de inmediato.**

> El LM35 se alimenta con 5 V, pero su **salida** nunca pasa de 1,5 V, por eso no daña el pin del ESP32 (que soporta hasta 3,3 V).

### LM35 + ESP32: ¿por qué 0 dB?

| 0 dB (recomendado) | 11 dB (por defecto) |
|---|---|
| 100 a 950 mV ÷ 10 | 150 a 3100 mV ÷ 10 |
| = **10 a 95 °C** | = **15 a 150 °C** |
| Cubre de sobra un aula | **Bajo 15 °C lee mal** |
| Escalón ≈ 0,027 °C | Escalón ≈ 0,08 °C |

> Una mañana fría en Loja puede estar bajo 15 °C → **usar 0 dB**.

### Calibración y ruido

| `analogRead(pin)` | `analogReadMilliVolts(pin)` |
|---|---|
| Número crudo de **0 a 4095** | **Milivoltios** |
| Sin calibrar | Calibrados con los datos de fábrica (**eFuse**) |

> Como una balanza con su error anotado de fábrica: el chip guarda su propio error y el *core* lo corrige. **Para el LM35 usaremos `analogReadMilliVolts`**, que además ya da el valor en mV listo para dividir para 10.

| Remedio 1: hardware | Remedio 2: software |
|---|---|
| Condensador cerámico de **100 nF** (marcado **"104"**) entre Vout y GND, cerca del pin | Tomar varias muestras y **promediarlas** (media móvil, ver [Parte 3](Semana5_Parte3.md)) |

---

## 5. Del voltaje a la lectura del ADC (ejemplos resueltos)

Fórmulas que unen todo:

```math
\text{lectura} \approx \frac{V_{mV}}{V_{max\,mV}} \times 4096
\qquad\qquad
T = \frac{V_{mV}}{10}
```

### Ejemplo 1: el aula a 25 °C (atenuación 0 dB)

| Paso | Cálculo | Resultado |
|---|---|:---:|
| 1. Salida del LM35 | 10 mV × 25 | **250 mV** |
| 2. Lectura aproximada del ADC | 250 ÷ 1100 × 4096 | **≈ 931** |
| 3. De vuelta a °C (con mV calibrados) | 250 ÷ 10 | **25,0 °C** |

### Ejemplo 2: ¿qué resolución en °C tiene cada escalón?

| Atenuación | LSB (mV) | ÷ 10 mV/°C | Resolución en °C |
|---|:---:|:---:|:---:|
| 0 dB | ≈ 0,27 mV | ÷ 10 | ≈ **0,027 °C** |
| 11 dB | ≈ 0,8 mV | ÷ 10 | ≈ **0,08 °C** |

> Con cualquiera de las dos la resolución es mucho más fina que la exactitud del LM35 (0,5 °C). Recuerda: **resolución no es exactitud** (ver [Parte 1](Semana5_Parte1.md#8-cuantización-y-resolución-del-adc)).

### Ejemplo 3: Arduino UNO vs. ESP32

| | Arduino UNO | ESP32 (0 dB) |
|---|:---:|:---:|
| Fondo de escala | 5000 mV | ≈ 1100 mV |
| Escalones | 1024 | 4096 |
| LSB | ≈ 4,9 mV | ≈ 0,27 mV |
| Resolución con el LM35 | ≈ 0,49 °C | ≈ 0,027 °C |

---

## 6. Pantallas LCD 16x2

### ¿Qué es una LCD?

**LCD** = *Liquid Crystal Display* (pantalla de cristal líquido).

| Característica | Detalle |
|---|---|
| Luz | **No emite luz propia**: el cristal líquido deja pasar o bloquea la luz de la **retroiluminación** (LED de fondo) |
| Tipo | **Alfanumérica**: muestra texto, números y símbolos, **no gráficos** |
| Consumo y precio | Bajo consumo y muy económica |
| Usos | Termómetros, balanzas, medidores, paneles de control |
| Con el ESP32 | Muestra los valores medidos **sin necesitar computadora** |

### Formatos

| Formato | Columnas × filas | Caracteres |
|:---:|:---:|:---:|
| 16x2 (el más común) | 16 × 2 | **32** |
| 20x4 | 20 × 4 | **80** |

### 16 columnas y 2 filas

```text
      col: 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
         ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
 fila 0  │H │O │L │A │  │E │S │P │3 │2 │  │  │  │  │  │  │
         ├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤
 fila 1  │1 │6 │  │c │o │l │  │x │  │2 │  │f │i │l │a │s │
         └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
                16 columnas × 2 filas = 32 casillas
```

### Posición de cada casilla: (columna, fila)

| | Col 0 | … | Col 15 |
|---|:---:|:---:|:---:|
| **Fila 0** (arriba) | (0,0) | … | (15,0) |
| **Fila 1** (abajo) | (0,1) | … | **(15,1)** |

> Se cuenta **desde 0**, como los arreglos en C. La última casilla es la **(15,1)**.

### Cada casilla es una matriz de 5 × 8 puntos

```text
   La letra A          5 columnas × 8 filas = 40 puntos
   . █ █ █ .
   █ . . . █           Encendiendo unos puntos y apagando
   █ . . . █           otros se forma cada carácter.
   █ █ █ █ █
   █ . . . █
   █ . . . █
   █ . . . █
   . . . . .   ← la última fila queda libre para el cursor
```

### El controlador HD44780

```mermaid
flowchart LR
    A["ESP32<br/>dicta: 'escribe la A'"] --> B["HD44780<br/>sabe dibujar la A"]
    B --> C["Pantalla<br/>se encienden los puntos"]
```

> El ESP32 **no dibuja punto por punto**: le dicta al controlador qué letra va en cada casilla y el HD44780 hace el dibujo, como una secretaria a la que le dictas y ya sabe escribir.

### El ESP32 envía números: el código ASCII

| Carácter | Código ASCII | En binario |
|:---:|:---:|:---:|
| `A` | 65 | `0100 0001` |
| `B` | 66 | `0100 0010` |
| `a` | 97 | `0110 0001` |
| `0` | 48 | `0011 0000` |
| `5` | 53 | `0011 0101` |
| espacio | 32 | `0010 0000` |

> **Ojo:** el carácter `'5'` tiene el código **53**. No es lo mismo que el número 5.

### Tres memorias dentro del HD44780

| Memoria | Qué guarda | Analogía |
|---|---|---|
| **CGROM** | Formas de las letras ASCII, **grabadas de fábrica** | El libro de caligrafía |
| **DDRAM** | El **código de cada casilla**: lo que se ve (hasta **80 bytes** = 80 caracteres) | El tablero con las letras puestas |
| **CGRAM** | Hasta **8 caracteres propios** (0 a 7): °, flechas, iconos | Hojas en blanco para dibujos propios |

```mermaid
flowchart LR
    D["DDRAM<br/>código 65 en la casilla (0,0)"] --> R{"¿Código 0–7?"}
    R -- "Sí" --> G["CGRAM<br/>dibujo propio"]
    R -- "No" --> O["CGROM<br/>forma de fábrica de la 'A'"]
    G --> P["Puntos encendidos en la pantalla"]
    O --> P
```

### Los 16 pines de la LCD

```text
 Pin:  1   2   3   4   5   6   7   8   9   10  11  12  13  14  15  16
      VSS VDD  V0  RS  RW  E   D0  D1  D2  D3  D4  D5  D6  D7  A   K
```

| Pin | Nombre | Conexión / función |
|:---:|:---:|---|
| 1 | **VSS** | GND |
| 2 | **VDD** | 5 V (alimentación lógica) |
| 3 | **V0** | Contraste (cursor de un potenciómetro de 10 kΩ) |
| 4 | **RS** | *Register Select*: **0 = comando**, **1 = dato** |
| 5 | **R/W** | A **GND** → **solo escritura** (1 = lectura) |
| 6 | **E** | *Enable*: el "enter" que le dice a la LCD "lee ahora" |
| 7–14 | **D0–D7** | Datos: el byte con el código de la letra o del comando |
| 15 | **A** | Ánodo de la luz de fondo (+5 V) |
| 16 | **K** | Cátodo de la luz de fondo (GND) |

### Contraste (pin V0)

| Voltaje en V0 | Lo que se ve |
|---|---|
| Muy alto (≈ 5 V) | **Nada**: la pantalla parece apagada |
| Muy bajo (≈ 0 V) | **Cuadros negros** en todas las casillas |
| Intermedio | Letras nítidas: se ajusta girando el potenciómetro |

> Si al probar la LCD "no sale nada", lo primero es **girar el potenciómetro del contraste**.

### RS y E en una tabla

| Señal | Valor | Significado |
|---|:---:|---|
| RS | 0 | Lo que va en D0–D7 es un **comando** ("borra la pantalla", "mueve el cursor") |
| RS | 1 | Lo que va en D0–D7 es un **dato** (un carácter para mostrar) |
| R/W | 0 (GND) | Siempre **escribimos**; así ahorramos un pin |
| E | pulso 1 → 0 | "**Lee ahora**": el HD44780 lee en el flanco de bajada |

> Cómo se usan estas señales paso a paso, el modo 4 bits y el módulo I2C están en la [Parte 3](Semana5_Parte3.md).

---

## 7. Ejercicios de repaso

| # | Pregunta | Respuesta |
|:---:|---|---|
| 1 | Un amplificador pasa de 0,5 V a 5 V. ¿Cuántos dB de ganancia tiene? | 20·log₁₀(5 / 0,5) = 20·log₁₀(10) = **20 dB** |
| 2 | ¿Cuántas veces achica el voltaje una atenuación de 6 dB? | 10^(6/20) ≈ **2 veces** |
| 3 | El LM35 entrega 318 mV. ¿Qué temperatura hay? | 318 ÷ 10 = **31,8 °C** |
| 4 | ¿Cuántos mV entrega el LM35 a 18 °C? | 10 × 18 = **180 mV** |
| 5 | ¿Qué atenuación usarías para un sensor que entrega hasta 1,2 V? | La más baja que cubra 1200 mV → **2,5 dB** (100–1250 mV) |
| 6 | ¿Por qué el LM35 se alimenta con 5 V y no con 3,3 V? | Necesita **mínimo 4 V**; con 3,3 V da lecturas erráticas |
| 7 | ¿Cuántos caracteres tiene una LCD 20x4? | 20 × 4 = **80** |
| 8 | ¿Qué memoria guarda los caracteres propios? | La **CGRAM** (hasta 8) |
| 9 | ¿Para qué sirve el pin RS? | Elegir entre **comando (0)** y **dato (1)** |

---

## Resumen

| Tema | Lo más importante |
|---|---|
| **Decibelio** | Unidad **logarítmica** que compara dos magnitudes del mismo tipo |
| **Fórmulas dB** | Potencia: 10·log₁₀(P₂/P₁) · Voltaje: 20·log₁₀(V₂/V₁) |
| **Signo** | + ganancia · 0 igual · − atenuación |
| **Atenuación** | El "zoom" del ADC: 0 dB (hasta ≈ 950 mV) … 11 dB (hasta ≈ 3100 mV) |
| **Elegir atenuación** | La más baja que cubra el voltaje máximo del sensor → LM35 = **0 dB** |
| **Calibración** | `analogReadMilliVolts()` en vez de `analogRead()` |
| **LM35** | **10 mV/°C** → V = 10 mV × T y **T = mV / 10**; alimentarlo con **5 V (VIN)**, salida a **GPIO34** |
| **LCD 16x2** | 32 casillas de 5×8 puntos, controlador **HD44780** |
| **Memorias** | CGROM (fábrica) · DDRAM (lo que se ve) · CGRAM (8 propios) |
| **Pines clave** | RS: comando o dato · R/W a GND · E: "lee ahora" · V0: contraste |

---

<p align="center">&larr; <a href="Semana5_Parte1.md">Parte 1</a> · <a href="README.md">Índice de la Unidad 2</a> · <a href="Semana5_Parte3.md">Parte 3</a> &rarr;</p>
