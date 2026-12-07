# Parte 1 · Fundamentos de comunicación serial y UART

> Semana 7 · Unidad 2 · Sistemas Digitales · Universidad Nacional de Loja  
> **Objetivo:** entender cómo viaja un byte por UART y calcular cuánto tarda en llegar.

## 1. De los bits a la señal

Un **bit** vale 0 o 1; un **byte** agrupa 8 bits. En `01000001` (`A` en ASCII), `b7` es el bit más significativo (MSB) y `b0`, el menos significativo (LSB). Los bits se representan con niveles de tensión: en el ESP32, típicamente cerca de 0 V y 3,3 V. Los equipos conectados deben compartir **GND** para tener la misma referencia.

En **paralelo**, ocho líneas de datos pueden enviar ocho bits a la vez. En **serie**, una línea envía un bit detrás de otro y ahorra pines. El **protocolo** define las reglas; la **trama** agrupa los datos y sus señales de control. Un **buffer** retiene los bytes recibidos hasta que el programa los lee.

I2C y SPI son **síncronos**: comparten una señal de reloj. UART es **asíncrona**: no lleva reloj y los dos extremos acuerdan la velocidad. Una comunicación puede ser **simplex** (un solo sentido), **half-duplex** (ambos sentidos por turnos) o **full-duplex** (ambos a la vez).

## 2. UART: la trama 8N1

UART comunica dos equipos punto a punto. Como cada equipo tiene su propia línea de transmisión (**TX**) y de recepción (**RX**), pueden enviar y recibir a la vez. En `8N1`, cada byte ocupa **10 tiempos de bit**: un inicio en `0`, ocho bits de datos (LSB primero), sin paridad y una parada en `1`. En reposo, la línea sigue en `1` y ese tiempo no se cuenta como parte de la trama.

| Carácter | Byte escrito de MSB a LSB | Inicio | Datos en orden de envío | Parada |
|---|---|:---:|---|:---:|
| `A` | `01000001` | `0` | `1 0 0 0 0 0 1 0` | `1` |
| `B` | `01000010` | `0` | `0 1 0 0 0 0 1 0` | `1` |

El receptor detecta el flanco de bajada del inicio, espera aproximadamente medio bit para validar el inicio y luego muestrea una vez por tiempo de bit, cerca del centro de cada celda. Si `Serial.begin(115200)` y el Monitor Serie está en `9600`, las muestras caen fuera de lugar y aparecen caracteres incorrectos.

## 3. Tiempo de transmisión

En UART binaria, un símbolo transporta un bit: `tiempo de bit = 1 / baudios`. En 8N1, la tasa útil máxima sin pausas es `baudios / 10` bytes/s.

| Velocidad | Tiempo por bit | Tiempo por byte (8N1) | Bytes/s (8N1) |
|---:|---:|---:|---:|
| 9600 baudios | 104,17 µs | 1,042 ms | 960 |
| 115 200 baudios | 8,68 µs | 86,81 µs | 11 520 |

**Ejercicio.** Enviar `Hola` sin salto de línea son 4 bytes × 10 bits = 40 bits. A 9600 baudios tarda `40 / 9600 s ≈ 4,17 ms`. Con `Serial.println("Hola")` también viajan `\r` y `\n`: 6 bytes, ≈ 6,25 ms sin pausas.

## 4. Conexión con el ESP32

1. Cruzá `TX A → RX B` y `TX B → RX A`, y uní `GND A ↔ GND B`.
2. Configurá la misma velocidad y formato de trama en ambos extremos.
3. Respetá los niveles eléctricos: no conectes un TX de 5 V directamente a un RX del ESP32. Usá un adaptador de nivel adecuado. RS-232 tampoco es UART lógica de 3,3 V: requiere un transceptor.

En el **ESP32 clásico** de las diapositivas, `Serial` usa UART0 para la consola (GPIO1/TX y GPIO3/RX). Para las prácticas, se puede configurar `Serial2` con RX en GPIO16 y TX en GPIO17 si la placa los deja libres; para `Serial1`, elegí pines disponibles explícitamente. No uses los pines de la memoria flash. El periférico UART de hardware arma las tramas y guarda los bytes recibidos; la CPU no tiene que generar cada bit.

En una DevKit con puente USB–serie, la PC habla **USB** con el puente (CP2102 o CH340, por ejemplo) y el puente habla **UART** con el ESP32.

**Fuente:** *Semana 7 — Interfaces de comunicación serial: UART, I2C y SPI*, diapositivas 1–26, Ing. Luis Sinche Cueva.

[Índice de la unidad](README.md) · [Siguiente: I2C](Semana7_Parte2.md)
