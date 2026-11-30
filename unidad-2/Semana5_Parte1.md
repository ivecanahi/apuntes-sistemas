# Parte 1 · Procesamiento digital de señales y pantallas LCD en ESP32

> **Martes 24/11/2026** · Semana 5 · Unidad 2  
> Sistemas Digitales · Carrera de Computación · UNL · Ing. Luis Sinche Cueva  
> **Objetivo:** explicar cómo el ESP32 convierte una señal analógica (la temperatura) en números, calcular el muestreo y la resolución de esa conversión, y describir cómo se procesan esos números para tomar decisiones.  
> **Lo usaremos en:** la práctica del viernes, un monitor de temperatura con LM35 y pantalla LCD.

---

## Índice

1. [¿Cuántos números caben en N bits?](#1-cuántos-números-caben-en-n-bits)
2. [Señal analógica y señal digital](#2-señal-analógica-y-señal-digital)
3. [¿Qué es el procesamiento digital de señales (DSP)?](#3-qué-es-el-procesamiento-digital-de-señales-dsp)
4. [La cadena de digitalización](#4-la-cadena-de-digitalización)
5. [Filtros: pasa bajos, pasa altos y pasa banda](#5-filtros-pasa-bajos-pasa-altos-y-pasa-banda)
6. [Muestreo](#6-muestreo)
7. [Teorema de Nyquist y aliasing](#7-teorema-de-nyquist-y-aliasing)
8. [Cuantización y resolución del ADC](#8-cuantización-y-resolución-del-adc)
9. [LSB: la altura de un escalón](#9-lsb-la-altura-de-un-escalón)
10. [Operaciones fundamentales del DSP](#10-operaciones-fundamentales-del-dsp)
11. [El ADC del ESP32](#11-el-adc-del-esp32)
12. [Exposición: pantallas LCD en el ESP32](#12-exposición-pantallas-lcd-en-el-esp32)
13. [Resumen de fórmulas](#-resumen-de-fórmulas)

---

## 1. ¿Cuántos números caben en N bits?

> **Regla:** con **N** bits hay **2ᴺ** valores posibles, y se cuenta desde **0** hasta **2ᴺ − 1**.

| Bits (N) | Valores (2ᴺ) | Rango | Dónde se usa |
|:---:|:---:|:---:|---|
| 1 | 2 | 0 a 1 | Un solo bit |
| 3 | 8 | 0 a 7 | El ejemplo de la clase |
| 10 | **1024** | 0 a 1023 | ADC del Arduino UNO |
| 12 | **4096** | 0 a 4095 | ADC del ESP32 |

### Bits del procesador vs. bits del ADC

Son dos cosas distintas, no hay que confundirlas:

| Placa | Bus de datos (procesador) | Resolución del ADC |
|---|:---:|:---:|
| Arduino UNO (ATmega328P) | 8 bits | 10 bits → 1024 valores |
| ESP32 | 32 bits | 12 bits → 4096 valores |

Los **4096** del ESP32 salen de que su ADC trabaja con **12 bits** (2¹² = 4096).

---

## 2. Señal analógica y señal digital

> *El mundo es continuo; el microcontrolador solo entiende números.*

| Analógica = rampa | Digital = escalera |
|---|---|
| Puede tomar **cualquier valor**, en **cualquier instante** | Solo toma **ciertos valores**, en **instantes separados** |
| Ej.: la temperatura del aula pasa de 15 °C a 18 °C recorriendo infinitos valores intermedios | Ej.: un sensor digitalizado pasa de 15 → 16 → 17 → 18 |

**¿Qué ganamos y qué perdemos al digitalizar?**

- **Ganamos:** podemos procesar la señal con código (filtrar, calcular, decidir).
- **Perdemos:** los valores intermedios. Ese "hueco" entre escalones es **pérdida de información**.

---

## 3. ¿Qué es el procesamiento digital de señales (DSP)?

El **procesamiento digital de señales** (PDS, o **DSP** por *Digital Signal Processing*) transforma variables físicas continuas en **secuencias de números** que un microcontrolador puede procesar.

> En una frase: **convertir la señal en una lista de números y hacer cuentas con ellos.**

| | Qué hace | Ejemplo |
|---|---|---|
| **Convertir** | Pasar a unidades físicas | De mV a °C |
| **Limpiar** | Reducir el ruido (filtrar) | Promediar varias lecturas |
| **Decidir** | Actuar según el valor | Encender un ventilador o una alarma si hace calor |
| **Mostrar o enviar** | Sacar el resultado | En una LCD (**Unidad 2**) o por internet (**Unidad 3**) |

### Beneficios del DSP frente a un circuito analógico

- **Inmunidad al ruido:** los datos binarios toleran mejor el ruido y se evitan interferencias.
- **Reprogramabilidad:** los filtros se actualizan **por código**, sin cambiar el hardware.
- **Precisión estable:** menos deriva térmica y menos envejecimiento que un circuito analógico.

---

## 4. La cadena de digitalización

```mermaid
flowchart LR
    A["Sensor<br/>LM35: °C → mV"] --> B["ADC<br/>muestrea y cuantiza"]
    B --> C["Código<br/>escala, filtra, decide"]
    C --> D["Salida<br/>LED, LCD, red"]
```

Pasos dentro de la digitalización:

1. **Sensor:** captura la magnitud física (en nuestro caso el **LM35** convierte grados Celsius en milivoltios).
2. **Muestreo:** discretización **en el tiempo** (se mide cada cierto intervalo).
3. **Cuantificación:** discretización **en amplitud** (se redondea al escalón más cercano).
4. **Codificación:** el escalón se guarda como un número binario.

> **ADC** = *Analog to Digital Converter* (convertidor **analógico → digital**). Es un periférico del microcontrolador que mide un voltaje y lo convierte en un número.
>
> **Ojo:** No confundir con el **DAC** = *Digital to Analog Converter* (convertidor **digital → analógico**), que hace lo contrario.

---

## 5. Filtros: pasa bajos, pasa altos y pasa banda

El ruido se puede quitar de dos formas:

- **Por hardware:** con resistencias, capacitores e inductores.
- **Por software:** con código (es lo que haremos en el curso).

| Filtro | Deja pasar | Bloquea | Ejemplo cotidiano |
|---|---|---|---|
| **Pasa bajos** | Frecuencias bajas | Frecuencias altas | Los "bajos" de los parlantes del carro |
| **Pasa altos** | Frecuencias altas | Frecuencias bajas | Quitar el zumbido grave de un micrófono |
| **Pasa banda** | Una banda de frecuencias | Las de abajo **y** las de arriba | La **radio** : deja pasar solo la emisora que sintonizas |

> El pasa banda es una combinación de pasa bajos y pasa altos; no se arma con un solo par resistencia‑capacitor, necesita más componentes.

---

## 6. Muestreo

### Muestra vs. muestreo

| Concepto | Definición | Analogía |
|---|---|---|
| **Muestra** | El valor de la señal en **un** instante | Una sola foto |
| **Muestreo** | Tomar muestras a **intervalos fijos** | Una película de 24 fotos por segundo |

> **Ojo:** El intervalo **siempre debe ser el mismo**. No vale "saco una foto, salto 5, saco otra, salto 10, salto 3…".

**Notación:** `x[n]` = la muestra número *n* → `x[0], x[1], x[2], …`

### Periodo y frecuencia de muestreo

| Símbolo | Nombre | Significado | Unidad |
|:---:|---|---|:---:|
| **T** | Periodo | Tiempo de un ciclo | s |
| **f** | Frecuencia | Ciclos por segundo | Hz |
| **Tₛ** | Periodo de muestreo | Tiempo **entre dos muestras** | s |
| **fₛ** | Frecuencia de muestreo | **Muestras por segundo** | Hz |

```math
f_s = \frac{1}{T_s}
```

**Ejemplos:**

| Tₛ | fₛ |
|:---:|:---:|
| 100 ms = 0,1 s | 1 / 0,1 = **10 Hz** |
| 250 ms = 0,25 s | 1 / 0,25 = **4 Hz** (4 muestras por segundo) |

> Entre dos muestras **el ADC no ve nada**: por eso importa elegir bien Tₛ.

---

## 7. Teorema de Nyquist y aliasing

### Teorema de muestreo de Nyquist

```math
f_s > 2 \cdot f_{max}
```

- **f_max** es la componente más rápida de la señal (lo que más rápido cambia).
- Ejemplo: una señal de **3 Hz** necesita **fₛ mayor que 6 Hz**.

### Aliasing (efecto alias)

Si muestreamos **demasiado lento** (no se cumple Nyquist), las frecuencias altas se interpretan erróneamente como frecuencias bajas.

> Como las ruedas que parecen girar al revés en un video: la cámara toma pocas fotos por segundo y la rueda parece ir lenta o hacia atrás.

**¿A qué frecuencia aparece la señal falsa?**

```math
f_{falsa} = \left| f - k \cdot f_s \right|
```

donde **k** es el número entero que dé el resultado más pequeño.

**Ejemplo resuelto:**

| Dato | Valor |
|---|---|
| Tₛ | 250 ms → fₛ = 4 Hz |
| Señal | 3 Hz → Nyquist pide fₛ > 6 Hz |
| ¿Se cumple? | 4 < 6 → **hay aliasing** |
| Señal falsa (k = 1) | \|3 − 1·4\| = **1 Hz** |

**Solución:** muestrear más rápido o poner un **filtro anti‑aliasing** (pasa bajos) **antes del ADC**.

### ¿Y la temperatura? 
| < 1 Hz | 1 Hz | 10 Hz |
|:---:|:---:|:---:|
| Rapidez de cambio de la temperatura | Ya cumple Nyquist | **Lo que usaremos**, para poder promediar |

> **Sostenibilidad:** muestrear más rápido de lo necesario no da más información y gasta CPU y energía. Usamos 10 Hz solo porque queremos promediar 10 muestras por segundo.

---

## 8. Cuantización y resolución del ADC

### Cuantizar = redondear al escalón más cercano

> Con una regla que tiene marcas cada centímetro, algo que mide **5,3 cm** se anota como **5**. El **0,3 se pierde**.

- **Error de cuantización:** lo que se pierde al redondear; como máximo **medio escalón (±½ LSB)**.

### Resolución: cuántos escalones tiene el ADC

| Bits (N) | Escalones (2ᴺ) | Números posibles | Ejemplo |
|:---:|:---:|:---:|---|
| 3 | 8 | 0 a 7 | La figura de la clase |
| 10 | 1024 | 0 a 1023 | Arduino UNO (AVR) |
| 12 | 4096 | 0 a 4095 | ESP32 |

> **Más bits → escalones más pequeños → más detalle.**

### Resolución ≠ exactitud

| Resolución | Exactitud |
|---|---|
| Qué tan **pequeño** es cada escalón | Qué tan **cerca** está la lectura del valor real |

> Una balanza con 3 decimales pero descalibrada 50 g muestra mucho detalle y aun así se equivoca. Al ADC del ESP32 le pasa algo parecido por el ruido.

### ¿Cómo encuentra el ADC el número? (ADC tipo SAR)

El ADC del ESP32 es de **aproximaciones sucesivas (SAR)**: hace una **búsqueda binaria**, una pregunta por bit.

Ejemplo con 3 bits y una entrada de 5,3 escalones:

| Pregunta | Respuesta | Bit |
|:---:|:---:|:---:|
| ¿≥ 4? | Sí | 1 |
| ¿≥ 6? | No | 0 |
| ¿≥ 5? | Sí | 1 |
| **Resultado** | `101` = **5** | el 0,3 se pierde |

> Con 12 bits, el ESP32 hace **12 preguntas** y obtiene un número de 0 a 4095.

---

## 9. LSB: la altura de un escalón

El **LSB** (*Least Significant Bit*) es la **altura de un escalón**, es decir, el voltaje más pequeño que el ADC puede distinguir.

```math
LSB = \frac{\text{fondo de escala}}{2^N}
```

- **Fondo de escala:** el voltaje máximo que mide el ADC (la altura total de la escalera).
- **2ᴺ:** el número de escalones.

> **Analogía:** una escalera de **1 m** con **8 peldaños** → 1 m ÷ 8 = **12,5 cm** por peldaño.

### LSB en placas reales

| Placa | Cálculo | LSB |
|---|:---:|:---:|
| Arduino UNO (10 bits, 5 V) | 5000 mV ÷ 1024 | **≈ 4,9 mV** por escalón |
| ESP32 a 0 dB (12 bits, ≈ 1,1 V) | 1100 mV ÷ 4096 | **≈ 0,27 mV** por escalón |
| ESP32 a 11 dB (12 bits, ≈ 3,3 V) | 3300 mV ÷ 4096 | **≈ 0,81 mV** por escalón |

> Trabajamos en **milivoltios** porque el LM35 entrega su señal en milivoltios.

### ¿Por qué el ESP32 usa 1100 mV y no 3300 mV? 
- El **Arduino UNO** se alimenta con 5 V y su ADC usa esos **5 V como regla**.
- El **ESP32** se alimenta con 3,3 V, pero su ADC usa una **regla interna (Vref) de ≈ 1,1 V**. Esa es su configuración base (**0 dB**).
- Para medir voltajes mayores se usa la **atenuación** (ver sección 11 y la [Parte 2](Semana5_Parte2.md)).

### Lectura de un valor

| Lectura del ADC | Voltaje aproximado (a 11 dB) |
|:---:|:---:|
| 0 | ≈ 0 V |
| 2048 | ≈ 1,65 V |
| 4095 | ≈ 3,3 V (máximo) |

```math
V \approx \text{lectura} \times \frac{V_{ref}}{2^N}
```

---

## 10. Operaciones fundamentales del DSP

| # | Operación | Para qué sirve |
|:---:|---|---|
| 1 | **Filtrado digital** | Limpiar el ruido |
| 2 | **Transformada rápida de Fourier (FFT)** | Ver qué frecuencias forman la señal |
| 3 | **Convolución discreta** | Combinar las muestras con los coeficientes de un filtro |
| 4 | **ADC del ESP32** | Convertir lo analógico en digital |

### 10.1 Filtrado digital: FIR e IIR

| Tipo | Usa | Característica |
|---|---|---|
| **FIR** (*Finite Impulse Response*) | La muestra actual y **muestras de entrada pasadas** | Siempre estable; ej. el promedio móvil |
| **IIR** (*Infinite Impulse Response*) | Entradas **y también salidas pasadas** (realimentación) | Necesita menos cálculos para el mismo efecto, pero puede volverse inestable |

### 10.2 Filtro de promedio móvil (media móvil)

Suma las últimas **N** muestras y las divide para **N**:

```math
y[n] = \frac{1}{N} \sum_{k=0}^{N-1} x[n-k] = \frac{x[n] + x[n-1] + \dots + x[n-N+1]}{N}
```

**Ejemplo del grupo (sensor de temperatura, N = 5):**

| Muestra | x₀ | x₁ | x₂ | x₃ | x₄ |
|---|:---:|:---:|:---:|:---:|:---:|
| Temperatura (°C) | 26 | 25 | 25 | 25,5 | **40** |

El **40** es un pico falso (un fallo del sensor). Al promediar:

```math
y = \frac{26 + 25 + 25 + 25{,}5 + 40}{5} = \frac{141{,}5}{5} = 28{,}3\ ^\circ C
```

El pico ya no "manda" la lectura: pasa de 40 °C a 28,3 °C. Con más muestras (N más grande) su efecto se diluye todavía más.

| Ventajas | Desventajas |
|---|---|
| Muy fácil de programar | Tiene **retardo**: la señal filtrada reacciona tarde |
| Reduce el ruido y las interferencias | Un N muy grande suaviza tanto que se pierden cambios rápidos |

> En la gráfica de la exposición, el punto más bajo de la señal con ruido estaba en ≈ 29 s y en la señal filtrada aparecía desplazado: ese desfase es el **retardo** del filtro.

### 10.3 FFT: Transformada Rápida de Fourier

La **FFT** (*Fast Fourier Transform*) es un algoritmo que **descompone una señal compleja en las frecuencias individuales que la forman**. Pasa la señal del dominio del **tiempo** al dominio de la **frecuencia**.

**Ejemplo de la exposición** (muestreo a 1000 Hz):

| Componente | Frecuencia | Cómo se ve |
|---|:---:|---|
| Señal principal | 50 Hz | Amplitud grande, más lenta |
| Ruido | 120 Hz | Amplitud pequeña, más rápida |

La FFT muestra dos "picos" (en 50 Hz y en 120 Hz); así sabemos qué frecuencia es ruido y podemos filtrarla.

**Usos:** medir la frecuencia dominante y analizar sonidos y vibraciones.

En el ESP32 se usa la librería **`arduinoFFT`**.

### 10.4 Convolución discreta

Operación matemática que **combina las muestras con los coeficientes del filtro**. Un filtro FIR es justamente una convolución:

```math
y[n] = \sum_{k=0}^{M-1} h[k] \cdot x[n-k]
```

> El promedio móvil es una convolución donde todos los coeficientes valen `h[k] = 1/N`.

---

## 11. El ADC del ESP32

### Características

- **2 convertidores** (ADC1 y ADC2), **18 canales** en total.
- **12 bits** de resolución → valores de **0 a 4095**.
- Rango nominal: hasta ≈ **3,3 V** usando atenuación.

### ADC1 vs. ADC2

| | ADC1 | ADC2 |
|---|---|---|
| Pines | GPIO **32 a 39** | GPIO 0, 2, 4, 12–15, 25–27 |
| Canales | 8 | 10 |
| Con Wi‑Fi | Siempre funciona | **No funciona con el Wi‑Fi encendido** (lo usa internamente) |
| Uso en el curso | **El que usaremos** | Evitarlo; varios son pines de *strapping* |

> Para el sensor usaremos **GPIO34** (ADC1, solo entrada).

### Atenuación (adelanto)

Por defecto el ADC "ve" hasta ≈ 1,1 V (**0 dB**). Con **atenuación** se puede ampliar el rango hasta ≈ 3,1 V (**11 dB**, el máximo). Si a 0 dB le llega una señal de 2 V, **se satura**: la lectura queda pegada en 4095 y no sirve.

> **Ojo:** **Nunca conectar 5 V directo a un pin del ESP32**: sus pines trabajan a 3,3 V y se pueden dañar. Si el sensor entrega 5 V, hay que reducir la señal (por ejemplo, con un divisor de voltaje).

Los rangos exactos y qué significan los **decibelios** están en la [Parte 2](Semana5_Parte2.md).

---

## 12. Exposición: pantallas LCD en el ESP32

> Resumen de la segunda parte de la exposición de los compañeros. El tema se profundiza en la [Parte 3](Semana5_Parte3.md).

### Formatos y características

| Formato | Columnas × filas | Caracteres |
|:---:|:---:|:---:|
| 16x2 (el más común) | 16 × 2 | **32** |
| 20x4 | 20 × 4 | **80** |

- **LCD** = *Liquid Crystal Display* (pantalla de cristal líquido). **No emite luz propia**: deja pasar la luz de la **retroiluminación**.
- Es **alfanumérica**: muestra texto y números, **no gráficos**.
- Bajo consumo y muy económica. Se usa en termómetros, balanzas, medidores y paneles de control.
- Con el ESP32 permite **ver los valores medidos sin computadora**.

### Controlador HD44780

Cada carácter es una matriz de **5 × 8** puntos. Dentro del controlador hay tres memorias:

| Memoria | Qué guarda |
|---|---|
| **DDRAM** | El texto que se muestra (hasta **80 bytes** = 80 caracteres) |
| **CGROM** | Las formas de los caracteres ASCII, grabadas de fábrica |
| **CGRAM** | Hasta **8 caracteres personalizados** (símbolo de grados °, flechas, iconos) |

- Alimentación lógica: **5 V**.
- **Contraste** ajustable con un potenciómetro: en un extremo no se ve nada y en el otro se ven todos los cuadros en negro.

### Pines de la LCD

| Pin | Nombre | Conexión / función |
|:---:|:---:|---|
| 1 | **VSS** | GND |
| 2 | **VDD** | 5 V (alimentación) |
| 3 | **V0** | Contraste (cursor del potenciómetro de 10 kΩ) |
| 4 | **RS** | Selección: **0 = comando**, **1 = dato** |
| 5 | **R/W** | A **GND** → **solo escritura** (1 = lectura) |
| 6 | **E** | *Enable*: el "enter" que le dice a la LCD "lee ahora" |
| 7–14 | **D0–D7** | Datos (modo 8 bits, o solo D4–D7 en modo 4 bits) |
| 15 | **A** | Ánodo de la luz de fondo (+5 V) |
| 16 | **K** | Cátodo de la luz de fondo (GND) |

### Conexión directa vs. adaptador I2C

| Modo | Pines del ESP32 |
|---|:---:|
| Paralelo 8 bits | 10 |
| Paralelo 4 bits | 6 |
| **Adaptador I2C** | **2** |

El **adaptador I2C (PCF8574)** convierte los **2 hilos del I2C** en **8 salidas paralelas** hacia la LCD:

- **SDA** (*Serial Data*): datos → **GPIO21**.
- **SCL** (*Serial Clock*): reloj, sincroniza la transmisión → **GPIO22**.
- **Dirección I2C:** `0x27` (PCF8574) o `0x3F` (PCF8574A). Se averigua con un **escáner I2C**.
- Incluye el **potenciómetro de contraste** y el **jumper de luz** (retroiluminación).
- El bus I2C se puede **compartir con otros sensores**.

### Ejemplo mostrado en la exposición

Lee el ADC, promedia **10** muestras y muestra el valor y el porcentaje en la LCD cada 100 ms:

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);   // dirección, columnas, filas

const int PIN_ADC = 34;               // ADC1, solo entrada
const int N = 10;                     // muestras para el promedio
int lecturas[N];
int indice = 0;
long suma = 0;

void setup() {
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("ADC:");
  lcd.setCursor(0, 1);
  lcd.print("Nivel:");
  for (int i = 0; i < N; i++) lecturas[i] = 0;
}

void loop() {
  // búfer circular: sale la lectura más vieja, entra la nueva
  suma -= lecturas[indice];
  lecturas[indice] = analogRead(PIN_ADC);   // 0 a 4095
  suma += lecturas[indice];
  indice = (indice + 1) % N;

  int promedio = suma / N;
  float porcentaje = promedio * 100.0 / 4095.0;

  lcd.setCursor(5, 0);
  lcd.print(promedio);
  lcd.print("    ");          // borra restos del valor anterior
  lcd.setCursor(7, 1);
  lcd.print(porcentaje, 1);
  lcd.print("%   ");

  delay(100);                  // fs = 10 Hz
}
```

---

## Resumen de fórmulas

| Concepto | Fórmula |
|---|---|
| Valores posibles con N bits | 2ᴺ (de 0 a 2ᴺ − 1) |
| Frecuencia de muestreo | fₛ = 1 / Tₛ |
| Teorema de Nyquist | fₛ > 2 · f_max |
| Frecuencia falsa (aliasing) | f_falsa = \|f − k · fₛ\| |
| LSB (altura de un escalón) | LSB = fondo de escala / 2ᴺ |
| Error de cuantización máximo | ± ½ LSB |
| Promedio móvil | y[n] = (1/N) · Σ x[n − k], k = 0 … N − 1 |
| Retardo del promedio móvil | N × Tₛ |

## Glosario rápido

| Sigla | Significado |
|---|---|
| **DSP / PDS** | Procesamiento digital de señales |
| **ADC** | Convertidor analógico → digital |
| **DAC** | Convertidor digital → analógico |
| **LSB** | Bit menos significativo; altura de un escalón |
| **SAR** | Registro de aproximaciones sucesivas (tipo de ADC) |
| **FIR / IIR** | Filtro de respuesta al impulso finita / infinita |
| **FFT** | Transformada rápida de Fourier |
| **I2C** | Bus serie de 2 hilos (SDA y SCL) |

---

<p align="center">&larr; <a href="README.md">Índice de la Unidad 2</a> · <a href="Semana5_Parte2.md">Parte 2</a> &rarr;</p>
