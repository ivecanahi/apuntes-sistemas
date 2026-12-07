# Parte 3 · SPI y elección de la interfaz

> Semana 7 · Unidad 2 · Sistemas Digitales · Universidad Nacional de Loja  
> **Objetivo:** explicar cómo SPI intercambia bits y elegir entre UART, I2C y SPI según el dispositivo.

## 1. Las cuatro señales de SPI

SPI es **síncrono**: el controlador genera el reloj. En la conexión de cuatro hilos, ambos extremos intercambian datos al mismo tiempo. No hay direcciones ni ACK en SPI como protocolo de bus.

| Señal | Sentido | Función |
|---|---|---|
| SCK | Controlador → periféricos | Marca el ritmo del intercambio |
| MOSI / COPI | Controlador → periféricos | Transporta los datos que salen del controlador |
| MISO / CIPO | Periférico seleccionado → controlador | Transporta los datos que vuelven |
| CS / SS | Controlador → un periférico | Selecciona el dispositivo, normalmente en bajo |

Con varios periféricos, SCK, MOSI y MISO se comparten y cada dispositivo tiene su propio CS. El periférico no seleccionado debe soltar MISO para evitar conflictos. **Tres periféricos** requieren `3 + 3 = 6` líneas de señal, además de GND. MOSI y MISO no se cruzan: el nombre indica el sentido de la señal en todo el bus.

## 2. Qué pasa durante una transferencia

Se puede imaginar un registro de desplazamiento a cada lado: con cada ciclo de reloj, cada extremo envía un bit y recibe otro. Después de 8 ciclos, intercambiaron un byte. Si al controlador solo le interesa leer, envía un byte de relleno para generar esos ciclos (`0x00` o `0xFF`, según el periférico). Lo habitual es enviar el MSB primero, pero el orden puede configurarse.

SPI no agrega bits de inicio o parada. Mantener CS activo puede enmarcar **varios bytes** de una misma transacción. El comando, la longitud y cualquier confirmación adicional los define el periférico; consultá su hoja de datos.

## 3. Los cuatro modos de reloj

**CPOL** fija el nivel de SCK en reposo. **CPHA** indica si el receptor muestrea en el primer o segundo flanco de cada ciclo. El primer flanco siempre sale del estado de reposo.

| Modo | CPOL | CPHA | Flanco de muestreo |
|:---:|:---:|:---:|---|
| 0 | 0 | 0 | Primero: subida |
| 1 | 0 | 1 | Segundo: bajada |
| 2 | 1 | 0 | Primero: bajada |
| 3 | 1 | 1 | Segundo: subida |

Si elegís un modo incorrecto, el periférico puede leer bits corridos o valores inválidos. Verificá también el orden de los bits y la frecuencia máxima admitida.

En el **ESP32 clásico** de las diapositivas, SPI0 y SPI1 se reservan para la memoria flash; SPI2 (HSPI) y SPI3 (VSPI) se pueden usar con periféricos. En el DevKit V1, los pines habituales de VSPI son **SCK GPIO18**, **MISO GPIO19**, **MOSI GPIO23** y **CS GPIO5** (según configuración).

## 4. ¿Cuál conviene?

| Criterio | UART | I2C | SPI |
|---|---|---|---|
| Señales sin GND | 2: TX y RX | 2: SDA y SCL | 3 + un CS por periférico |
| Reloj compartido | No | Sí | Sí |
| Sentido | Full-duplex | Half-duplex | Full-duplex |
| Destino | Punto a punto | Dirección | Línea CS |
| Confirmación del bus | No | ACK/NACK | No |
| Orden habitual | LSB primero | MSB primero | MSB primero, configurable |
| Velocidad típica del curso | 9600–115 200 bit/s | 100–400 kHz | Varios MHz, según el periférico |
| Ejemplo | Monitor Serie, GPS | Sensores, RTC, LCD con adaptador | Tarjeta SD, memoria flash, pantalla TFT |

**Ejercicio.** Para una pantalla a color que se redibuja muchas veces por segundo, elegí SPI si la pantalla lo admite. Requiere más pines, pero permite un reloj de varios MHz para mover los píxeles con mayor rapidez que el I2C estándar o rápido.

**Fuente:** *Semana 7 — Interfaces de comunicación serial: UART, I2C y SPI*, diapositivas 38–49, Ing. Luis Sinche Cueva.

[Anterior: I2C](Semana7_Parte2.md) · [Índice de la unidad](README.md)
