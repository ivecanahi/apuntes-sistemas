# Parte 3 · Programar la LCD por I2C y procesar la temperatura

> **Complemento de la Semana 5** · Unidad 2 · Basado en las diapositivas *Manejo de pantallas LCD 16x2* e *Introducción al procesamiento digital de señales*  
> Sistemas Digitales · Carrera de Computación · UNL · Ing. Luis Sinche Cueva  
> **Objetivo:** cubrir los temas de las diapositivas que no alcanzamos a ver en clase: cómo se le habla al HD44780, el módulo I2C, la librería LiquidCrystal I2C, cómo planificar la pantalla y cómo procesar la lectura (escalar, filtrar y decidir).  
> **Lo usaremos en:** la práctica del viernes, el monitor de temperatura con LM35 y LCD.

---

## Índice

1. [Mapa de la práctica](#1-mapa-de-la-práctica)
2. [Cómo se le habla al HD44780](#2-cómo-se-le-habla-al-hd44780)
3. [Modo 4 bits y costo de la conexión directa](#3-modo-4-bits-y-costo-de-la-conexión-directa)
4. [El módulo I2C](#4-el-módulo-i2c)
5. [La librería LiquidCrystal I2C](#5-la-librería-liquidcrystal-i2c)
6. [Planificar y actualizar la pantalla](#6-planificar-y-actualizar-la-pantalla)
7. [Caracteres propios: el símbolo de grados](#7-caracteres-propios-el-símbolo-de-grados)
8. [Procesar los números: escalar, filtrar y decidir](#8-procesar-los-números-escalar-filtrar-y-decidir)
9. [Código completo de la práctica](#9-código-completo-de-la-práctica)
10. [Sostenibilidad](#10-sostenibilidad)
11. [Lista de verificación y errores comunes](#11-lista-de-verificación-y-errores-comunes)
12. [Resumen](#resumen)

---

## 1. Mapa de la práctica

```mermaid
flowchart LR
    subgraph Hardware
        S["LM35<br/>GPIO34"] --> A["ADC1<br/>0 dB, 12 bits"]
    end
    subgraph Código
        A --> E["Escalar<br/>mV ÷ 10.0"]
        E --> F["Filtrar<br/>media móvil N = 10"]
        F --> D["Decidir<br/>histéresis 28 / 26 °C"]
    end
    subgraph Salidas
        D --> L["LED de alarma<br/>GPIO2"]
        F --> P["LCD 16x2 por I2C<br/>GPIO21 / GPIO22"]
    end
```

| Pieza | Pin del ESP32 | Sección |
|---|:---:|:---:|
| LM35 (Vout) | GPIO34 | [Parte 2](Semana5_Parte2.md#4-el-sensor-lm35) |
| LCD por I2C (SDA / SCL) | GPIO21 / GPIO22 | 4 |
| LED de alarma | GPIO2 | 8 |

---

## 2. Cómo se le habla al HD44780

### RS: ¿es una orden o una letra?

| RS = 0 → **comando** | RS = 1 → **dato** |
|---|---|
| Una orden: borrar la pantalla, mover el cursor | Un carácter que se debe mostrar |
| *"Borra la pizarra"* | *"Escribe la A"* |

> **R/W va a GND: siempre escribimos.** Así nos ahorramos un pin del ESP32.

### E (Enable): el botón "enviar"

1. Poner **RS** (comando o dato).
2. Poner el **código** en los pines de datos.
3. Dar un **pulso en E**: "lee ahora".

> Como el botón "enviar" de un chat: escribes el mensaje, pero no llega hasta que presionas enviar. El HD44780 lee en el **flanco de bajada** de E (semana 4: flancos).

### Figura: diagrama de tiempos al escribir la letra A

```text
           preparar            enviar
        |<---------->|<------------------>|
RS   ___/‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾   RS = 1 (dato)
D7-0 ===X  0100 0001 (65 = 'A')  X=========   el código en los datos
E    ______________/‾‾‾‾‾‾‾\______________   pulso
                            ↑
                  flanco de bajada: el HD44780 lee aquí
```

### Escribir una letra en 3 pasos

| Paso | Qué se hace | Por qué |
|:---:|---|---|
| 1 | RS = 1 | Es un **dato** (una letra), no un comando |
| 2 | Código **65** en D0–D7 | 65 es la `A` en ASCII |
| 3 | Pulso en **E** | "Lee ahora" |
| **Resultado** | Aparece la **A** | El HD44780 la busca en la CGROM y la dibuja |

> Después **el cursor avanza solo**: el HD44780 guarda el código en la DDRAM y pasa a la casilla siguiente.

### Comandos más usados (RS = 0)

| Comando | Código (hex) | Qué hace |
|---|:---:|---|
| Borrar pantalla | `0x01` | Limpia todo y vuelve a (0,0). Es lento (≈ 2 ms) |
| Cursor al inicio | `0x02` | Vuelve a (0,0) sin borrar |
| Encender pantalla, sin cursor | `0x0C` | Display ON, cursor OFF |
| Modo 4 bits, 2 filas, 5×8 | `0x28` | Configuración inicial típica |
| Ir a la fila 0, columna c | `0x80 + c` | Mueve el cursor arriba |
| Ir a la fila 1, columna c | `0xC0 + c` | Mueve el cursor abajo |

> La librería envía estos comandos por nosotros; no hace falta memorizarlos, pero ayuda a entender qué hace `lcd.clear()` o `lcd.setCursor()`.

---

## 3. Modo 4 bits y costo de la conexión directa

### Modo 4 bits: el byte en dos mitades

```text
            'A' = 65 = 0100 0001
                        ────  ────
                         │     │
        1.ª mitad: 0100 ─┘     └─ 2.ª mitad: 0001
        por D4–D7 + pulso E       por D4–D7 + pulso E
```

| | Modo 8 bits | Modo 4 bits |
|---|:---:|:---:|
| Pines de datos | D0–D7 (8) | D4–D7 (4) |
| Pulsos en E por carácter | 1 | 2 |
| Pines del ESP32 (con RS y E) | 10 | **6** |
| Velocidad | Más rápido | Suficiente para texto |

> D0–D3 quedan libres: **se ahorran 4 pines** del ESP32.

### Costo de la conexión directa

| 6 | 1 | ≈ 12 |
|:---:|:---:|:---:|
| pines GPIO (RS, E, D4–D7) | potenciómetro para el contraste | cables en la protoboard |

> ¿Se puede con menos cables? **Sí**, con un módulo que hace este trabajo por nosotros.

---

## 4. El módulo I2C

### Un intérprete entre el ESP32 y la LCD

```mermaid
flowchart LR
    A["ESP32<br/>habla por 2 cables"] -- "SDA + SCL" --> B["Módulo PCF8574<br/>el intérprete"]
    B -- "RS, E, D4–D7, luz" --> C["LCD (HD44780)"]
```

| Parte del módulo | Para qué sirve |
|---|---|
| **Chip PCF8574** | **Expansor de E/S**: recibe órdenes por I2C y maneja **8 salidas** hacia la LCD |
| **Potenciómetro azul** | El **contraste**. Si no se ve nada, se gira con un destornillador |
| **Jumper de luz** | Activa la **retroiluminación** |
| **Pines** | GND, VCC, SDA, SCL |

### Figura: las 8 salidas del PCF8574

```text
   PCF8574          LCD
   P0  ──────────►  RS
   P1  ──────────►  R/W
   P2  ──────────►  E
   P3  ──────────►  Luz de fondo
   P4  ──────────►  D4
   P5  ──────────►  D5
   P6  ──────────►  D6
   P7  ──────────►  D7
```

> Es la conexión típica de los módulos comerciales: por eso usan **modo 4 bits**.

### I2C en una diapositiva

| Línea | Nombre | Función |
|---|---|---|
| **SDA** | *Serial Data* | Por donde viajan los bits |
| **SCL** | *Serial Clock* | Marca el ritmo de cada bit |

```text
   ESP32 (maestro)
     │ SDA ─────┬──────────┬──────────┬────
     │ SCL ─────┼──┬───────┼──┬───────┼──┬─
               ┌┴──┴┐     ┌┴──┴┐     ┌┴──┴┐
               │LCD │     │Sens│     │RTC │
               │0x27│     │0x76│     │0x68│
               └────┘     └────┘     └────┘
        varios dispositivos, los mismos 2 cables
```

> **Un pasillo con apartamentos:** varios dispositivos comparten los 2 cables. Cada uno tiene su **dirección** y el ESP32 "toca la puerta" del que le interesa. *(Detalle completo: semana 7.)*

### La dirección del módulo: 0x27 o 0x3F

| Dirección | Chip |
|:---:|:---:|
| `0x27` | PCF8574T |
| `0x3F` | PCF8574AT |

¿No sabes cuál es? Usa un **escáner I2C**: un programa que prueba todas las direcciones y muestra la que responde.

```cpp
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  Wire.begin(21, 22);                 // SDA, SCL
  Serial.println("Buscando dispositivos I2C...");
  for (byte dir = 1; dir < 127; dir++) {
    Wire.beginTransmission(dir);
    if (Wire.endTransmission() == 0) {   // 0 = alguien respondió
      Serial.print("Encontrado en 0x");
      Serial.println(dir, HEX);
    }
  }
}

void loop() {}
```

### Conexión del módulo al ESP32: solo 4 cables

```text
   Módulo I2C              ESP32
   ┌─────────┐
   │ GND  ───┼──────────── GND
   │ VCC  ───┼──────────── VIN (5 V)
   │ SDA  ───┼──────────── GPIO21
   │ SCL  ───┼──────────── GPIO22
   └─────────┘
```

| Módulo I2C | ESP32 |
|:---:|:---:|
| GND | GND |
| VCC | **VIN (5 V)** |
| SDA | **GPIO21** |
| SCL | **GPIO22** |

> El módulo tiene pines macho: usar **jumpers hembra‑macho** (hembra al módulo, macho a la protoboard).

### ¿5 V con un ESP32 de 3,3 V?

| Conexión directa | Módulo I2C |
|---|---|
| La LCD reconoce un "1" desde 2,2 V; el ESP32 da 3,3 V → **funciona** | Sus *pull‑ups* van a 5 V, pero la corriente que entra al ESP32 es muy pequeña (≈ 0,2 mA) |

> Lo ideal sería un **conversor de nivel lógico** (3,3 V ↔ 5 V). Para el curso, la conexión directa a 5 V es aceptable.

### Directa o con módulo I2C

| | Conexión directa | Módulo I2C |
|---|:---:|:---:|
| Pines del ESP32 | 6 | **2** |
| Cables totales | ≈ 12 + potenciómetro | **4** |
| Contraste | Potenciómetro externo | Tornillo del módulo |
| Velocidad | Más rápida | Suficiente para texto |
| Compartir el bus con otros sensores | No | **Sí** |
| Simulación en Wokwi | Sí | Sí |

---

## 5. La librería LiquidCrystal I2C

### Instalación

| Paso | Qué hacer |
|:---:|---|
| 1 | Arduino IDE → **Herramientas → Administrar bibliotecas** |
| 2 | Buscar **"LiquidCrystal I2C"** (autor: Frank de Brabander) |
| 3 | Instalar. Se hace **una sola vez** |
| Aviso | Puede decir *"puede ser incompatible con ESP32"*: **se ignora, funciona** |

> La librería mueve RS, E y los *nibbles* por nosotros: solo decimos **qué escribir y en qué casilla**.

### Funciones principales

| Función | Qué hace |
|---|---|
| `LiquidCrystal_I2C lcd(0x27, 16, 2);` | Crea la pantalla: dirección, columnas, filas |
| `lcd.init();` | Prepara el HD44780 (modo 4 bits) |
| `lcd.backlight();` / `lcd.noBacklight();` | Enciende o apaga la luz de fondo |
| `lcd.setCursor(col, fila);` | Mueve el cursor (cuenta desde 0) |
| `lcd.print("T: 21.3");` | Escribe texto o números |
| `lcd.clear();` | Borra todo (lento, ≈ 2 ms) |
| `lcd.createChar(n, patron);` | Guarda un carácter propio en la CGRAM (n = 0 a 7) |
| `lcd.write(n);` | Muestra el carácter propio número n |

### Primer programa: "Hola ESP32"

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27, 16, 2);

void setup() {
  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("HOLA ESP32");
  lcd.setCursor(0, 1);
  lcd.print("16 col x 2 filas");
}

void loop() {}
```

---

## 6. Planificar y actualizar la pantalla

### Planificar antes de programar

Dibujar la pantalla en papel, casilla por casilla:

```text
        0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15
      ┌──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┐
 0    │T │e │m │p │: │  │2 │1 │. │3 │° │C │  │  │  │  │
      ├──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┼──┤
 1    │A │l │a │r │m │a │: │  │N │O │  │  │  │  │  │  │
      └──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┴──┘
       └──── fijo ────┘     └ variable ┘
```

| Fijo: se escribe **una vez** | Variable: se **actualiza** |
|---|---|
| `"Temp:"` y `"Alarma:"` en `setup()` | El número y el SÍ/NO en `loop()`, desde la columna 6 y la 8 |

### Actualizar sin parpadeo ni restos

| Problema | Causa | Cómo se ve |
|---|---|---|
| **Parpadeo** | Usar `clear()` en cada vuelta | La pantalla queda en blanco un instante |
| **Restos** | Escribir un texto más corto encima de uno largo | Antes `"25.10"`, ahora `"9.5"` → se lee `"9.510"` |

```text
 Antes:   2 5 . 1 0
 Escribo: 9 . 5
 Se ve:   9 . 5 1 0   ← el "10" sobró del valor anterior
```

> **Solución:** sobrescribir **solo el valor**, con **ancho fijo**: volver a la posición del número y escribirlo rellenando con espacios.

```cpp
char texto[6];
dtostrf(temperatura, 5, 1, texto);   // ancho 5, 1 decimal → " 21.3" o "  9.5"
lcd.setCursor(6, 0);
lcd.print(texto);
```

---

## 7. Caracteres propios: el símbolo de grados

El símbolo **°** no viene en todas las LCD, así que lo dibujamos en la **CGRAM**. Cada fila del carácter (5 × 8) es un número de **5 bits**:

```text
 Fila   Bits     Dibujo
  0    00110    . . █ █ .
  1    01001    . █ . . █
  2    01001    . █ . . █
  3    00110    . . █ █ .
  4    00000    . . . . .
  5    00000    . . . . .
  6    00000    . . . . .
  7    00000    . . . . .
```

```cpp
byte grado[8] = {
  0b00110,
  0b01001,
  0b01001,
  0b00110,
  0b00000,
  0b00000,
  0b00000,
  0b00000
};

lcd.createChar(0, grado);   // se guarda en la CGRAM, posición 0
lcd.write(0);               // se muestra el símbolo °
```

| Regla | Detalle |
|---|---|
| Cuántos caben | Hasta **8 caracteres** propios (posiciones 0 a 7) |
| Cuándo crearlos | En `setup()`, después de `lcd.init()` |
| Cómo mostrarlos | `lcd.write(n)`, no `lcd.print(n)` |

Otras ideas: una flecha ↑ para "subiendo", una campana para la alarma, un termómetro.

---

## 8. Procesar los números: escalar, filtrar y decidir

```mermaid
flowchart LR
    M["mV del ADC<br/>213"] --> E["1. Escalar<br/>÷ 10.0"]
    E --> T["21,3 °C"]
    T --> F["2. Filtrar<br/>media móvil"]
    F --> D["3. Decidir<br/>histéresis"]
    D --> O["LED / LCD"]
```

### Paso 1: escalar a unidades físicas

| ADC | Escalar | Temperatura |
|:---:|:---:|:---:|
| 213 mV | ÷ 10 | **21,3 °C** |

> **Ojo:** cuidado con la **división entera** (semana 2):
> - Con enteros: `213 / 10` = **21** (se pierde el decimal).
> - Con `float`: `213 / 10.0` = **21.3**

### Paso 2: filtrar con la media móvil

```math
y[n] = \frac{x[n] + x[n-1] + \dots + x[n-N+1]}{N}
```

> **Como tus últimas 10 notas:** una mala nota no te hunde. Una lectura con ruido no mueve mucho el promedio.

| Parámetro | Valor en la práctica |
|---|:---:|
| N (muestras) | 10 |
| fₛ | 10 Hz (Tₛ = 100 ms) |
| Ventana | El **último segundo** |

#### El búfer circular: la fila de sillas

```text
  índice:  0    1    2    3    4    5    6    7    8    9
        ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
        │ x0 │ x1 │ x2 │ x3 │ x4 │ x5 │ x6 │ x7 │ x8 │ x9 │
        └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
          ▲                                             │
          └──────────── al llegar al final, vuelve ─────┘
     La muestra nueva ocupa la silla de la más vieja
```

En lugar de volver a sumar las 10 sillas cada vez, se actualiza la suma:

```math
\text{suma} = \text{suma} - \text{la más vieja} + \text{la nueva}
```

```cpp
suma = suma - muestras[indice] + nueva;
muestras[indice] = nueva;
indice = (indice + 1) % N;     // 0, 1, …, 9, 0, 1, …
float promedio = suma / (float)N;
```

#### Ejemplo paso a paso (N = 4 para que sea corto)

| Llega | Búfer | Suma | Promedio |
|:---:|---|:---:|:---:|
| — | [21, 21, 21, 21] | 84 | 21,0 |
| 22 | [**22**, 21, 21, 21] | 85 | 21,25 |
| 35 (ruido) | [22, **35**, 21, 21] | 99 | 24,75 |
| 21 | [22, 35, **21**, 21] | 99 | 24,75 |
| 22 | [22, 35, 21, **22**] | 100 | 25,0 |
| 21 | [**21**, 35, 21, 22] | 99 | 24,75 |
| 22 | [21, **22**, 21, 22] | 86 | 21,5 |

> El pico de 35 sube el promedio unos 4 °C y **desaparece solo** cuando sale del búfer. Con N = 10 el efecto sería todavía menor.

#### El precio del filtro: un retardo

```math
\text{Tiempo de respuesta} = N \times T_s = 10 \times 0{,}1\ \text{s} = 1\ \text{s}
```

| N grande | N pequeño |
|---|---|
| Muy liso pero **lento** | **Rápido** pero con ruido |

```text
 °C   señal real ─┐            ┌───────────
                  │            │
                  └────────────┘
 °C   filtrada   ─┐              ┌─────────
                   ╲            ╱
                    ╲__________╱
                  |<-N·Ts->|   ← llega tarde
```

### Paso 3: decidir con histéresis

| Un solo umbral (27 °C) | Dos umbrales |
|---|---|
| 26,9 → 27,1 → 26,95… | **Enciende a 28 °C** |
| El LED parpadea sin parar | **Apaga a 26 °C** |
| | El ruido no cruza 2 °C |

```text
 Estado
  ON   ─ ─ ─ ─ ─ ┌──────────◄───────────┐
                 │  baja: apaga a 26    │  sube: enciende a 28
                 ▼                      ▲
  OFF  ──────────┴──────────►───────────┘
       ──────────┼──────────────────────┼──────── °C
                26                     28
   Entre 26 y 28 °C el LED se queda como estaba
```

> **Como la boya de la cisterna:** la bomba arranca al 20 % y se detiene al 90 %, no en el mismo nivel.

```cpp
if (!alarma && temperatura >= 28.0) alarma = true;    // enciende
if (alarma && temperatura <= 26.0)  alarma = false;   // apaga
```

| Temperatura | Estado anterior | Estado nuevo |
|:---:|:---:|:---:|
| 27,5 °C | Apagada | Apagada |
| 28,1 °C | Apagada | **Encendida** |
| 27,0 °C | Encendida | Encendida (aún no baja a 26) |
| 25,9 °C | Encendida | **Apagada** |

---

## 9. Código completo de la práctica

Monitor de temperatura: **LM35 en GPIO34**, atenuación **0 dB**, muestreo a **10 Hz**, **media móvil de 10** muestras, **alarma con histéresis** en un LED y **LCD 16x2 por I2C**.

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// ---------- Hardware ----------
LiquidCrystal_I2C lcd(0x27, 16, 2);   // 0x27 o 0x3F (usar escáner I2C)
const int PIN_LM35 = 34;              // ADC1, solo entrada
const int PIN_LED  = 2;               // LED de alarma

// ---------- Muestreo y filtro ----------
const unsigned long TS_MS = 100;      // Ts = 100 ms → fs = 10 Hz
const int N = 10;                     // muestras de la media móvil
int muestras[N];
int indice = 0;
long suma = 0;
unsigned long ultimo = 0;

// ---------- Decisión (histéresis) ----------
const float T_ENCENDER = 28.0;
const float T_APAGAR   = 26.0;
bool alarma = false;

// ---------- Símbolo de grados ----------
byte grado[8] = {0b00110, 0b01001, 0b01001, 0b00110, 0, 0, 0, 0};

void setup() {
  pinMode(PIN_LED, OUTPUT);
  analogSetPinAttenuation(PIN_LM35, ADC_0db);   // rango 100–950 mV

  lcd.init();
  lcd.backlight();
  lcd.createChar(0, grado);

  // Parte fija: se escribe una sola vez
  lcd.setCursor(0, 0); lcd.print("Temp:");
  lcd.setCursor(0, 1); lcd.print("Alarma:");

  // Llenar el búfer con una primera lectura
  int primera = analogReadMilliVolts(PIN_LM35);
  for (int i = 0; i < N; i++) muestras[i] = primera;
  suma = (long)primera * N;
}

void loop() {
  if (millis() - ultimo < TS_MS) return;   // esperar a la siguiente muestra
  ultimo = millis();

  // 1) Medir (mV calibrados) y filtrar con búfer circular
  int mv = analogReadMilliVolts(PIN_LM35);
  suma = suma - muestras[indice] + mv;
  muestras[indice] = mv;
  indice = (indice + 1) % N;

  // 2) Escalar: T = mV / 10  (¡con 10.0 para no perder decimales!)
  float temperatura = (suma / (float)N) / 10.0;

  // 3) Decidir con histéresis
  if (!alarma && temperatura >= T_ENCENDER) alarma = true;
  if (alarma  && temperatura <= T_APAGAR)   alarma = false;
  digitalWrite(PIN_LED, alarma);

  // 4) Mostrar: solo la parte variable, con ancho fijo
  char texto[6];
  dtostrf(temperatura, 5, 1, texto);       // " 21.3"
  lcd.setCursor(6, 0);
  lcd.print(texto);
  lcd.write(0);                            // °
  lcd.print("C");

  lcd.setCursor(8, 1);
  lcd.print(alarma ? "SI" : "NO");
}
```

### Qué hace cada bloque

| Bloque | Tema | Dónde se vio |
|---|---|---|
| `analogSetPinAttenuation(..., ADC_0db)` | Atenuación | [Parte 2](Semana5_Parte2.md#3-atenuación-del-adc-del-esp32) |
| `millis()` cada 100 ms | Muestreo a fₛ = 10 Hz | [Parte 1](Semana5_Parte1.md#6-muestreo) |
| `analogReadMilliVolts` | Calibración | [Parte 2](Semana5_Parte2.md#calibración-y-ruido) |
| `suma - muestras[indice] + mv` | Media móvil con búfer circular | Sección 8 |
| `/ 10.0` | Escalar sin división entera | Sección 8 |
| `T_ENCENDER` / `T_APAGAR` | Histéresis | Sección 8 |
| `dtostrf` + `setCursor` | Ancho fijo, sin restos | Sección 6 |
| `createChar` / `write(0)` | Símbolo ° | Sección 7 |

> Se puede simular en **[Wokwi](https://wokwi.com)** antes de armarlo en la protoboard.

---

## 10. Sostenibilidad

| Dónde | Qué hacer | Por qué |
|---|---|---|
| **Luz de fondo** | `lcd.noBacklight()` cuando nadie mira; encenderla solo con alarma o al tocar un botón | Es un LED encendido todo el tiempo: lo que **más gasta** de la LCD |
| **Muestreo** | No muestrear más rápido de lo necesario | Más muestras no dan más información y gastan CPU y energía |
| **Resultado** | Menos consumo | Menos energía y **más vida útil** del dispositivo |

---

## 11. Lista de verificación y errores comunes

| Síntoma | Causa probable | Solución |
|---|---|---|
| La LCD enciende pero no muestra nada | Contraste mal ajustado | Girar el **potenciómetro azul** del módulo |
| Se ven cuadros negros en la fila de arriba | No se ejecutó `lcd.init()` o la dirección es incorrecta | Revisar el código y correr el **escáner I2C** |
| El escáner no encuentra nada | SDA y SCL invertidos o sin GND común | SDA → GPIO21, SCL → GPIO22, GND compartido |
| La temperatura salta mucho | Ruido | Condensador de **100 nF** y media móvil |
| La temperatura sale sin decimales | División entera | Dividir para **10.0** |
| Lecturas raras con el LM35 | Alimentado con 3,3 V | Alimentarlo desde **VIN (5 V)** |
| El LM35 se calienta | Conectado al revés | **Desconectar de inmediato** y revisar la cara plana |
| Aparecen números "sobrantes" | Restos del valor anterior | Ancho fijo con `dtostrf` o rellenar con espacios |
| La pantalla parpadea | `lcd.clear()` en cada vuelta | Escribir lo fijo en `setup()` y solo actualizar el valor |

---

## Resumen

| Tema | Lo más importante |
|---|---|
| **RS / E** | RS: 0 = comando, 1 = dato · E: pulso "lee ahora" (flanco de bajada) |
| **Modo 4 bits** | El byte se envía en dos mitades por D4–D7: se ahorran 4 pines |
| **Módulo I2C** | PCF8574 = intérprete; 4 cables: GND, VIN, **SDA = GPIO21**, **SCL = GPIO22** |
| **Dirección** | `0x27` (PCF8574T) o `0x3F` (PCF8574AT); si hay duda, escáner I2C |
| **Librería** | LiquidCrystal I2C: `init`, `backlight`, `setCursor`, `print`, `createChar`, `write` |
| **Pantalla** | Planificar en papel; lo fijo en `setup()`, lo variable con ancho fijo en `loop()` |
| **Escalar** | T = mV ÷ **10.0** |
| **Filtrar** | Media móvil N = 10 con búfer circular; retardo = N × Tₛ = 1 s |
| **Decidir** | Histéresis: enciende a 28 °C, apaga a 26 °C |

---

<p align="center">&larr; <a href="Semana5_Parte2.md">Parte 2</a> · <a href="README.md">Índice de la Unidad 2</a></p>
