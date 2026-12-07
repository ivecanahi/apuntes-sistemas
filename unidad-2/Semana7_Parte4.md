# Parte 4 · FreeRTOS en el ESP32: tareas, colas y mutex

> Semana 7 · Unidad 2 · Sistemas Digitales · Universidad Nacional de Loja
>
> **Objetivo:** separar un programa embebido en tareas y elegir cómo intercambiar datos y compartir periféricos sin que una tarea interfiera con otra.

## 1. Del `loop()` a las tareas

Un **RTOS** (*Real-Time Operating System*) ayuda a que el programa responda dentro de tiempos previsibles. No se trata de hacer todo más rápido: detectar un botón a tiempo puede importar más que actualizar una pantalla. FreeRTOS aporta prioridades y primitivas de espera, pero cumplir un plazo sigue dependiendo del diseño, la carga y cuánto demoran las operaciones.

En el ejemplo de la presentación, un `loop()` prende un LED, espera un segundo, lo apaga, espera otro segundo y recién lee el botón. Así revisa el botón aproximadamente cada dos segundos y puede perder una pulsación breve. En Arduino para ESP32, `delay()` pausa la tarea que ejecuta `loop()`, no todo el chip; el problema es que el botón también se atiende en esa misma tarea.

La alternativa es separar **LED**, **sensor** y **botón** en tareas. El botón puede leerse con una espera corta entre lecturas mientras la del LED espera más. Por ejemplo, `vTaskDelay(pdMS_TO_TICKS(20))` bloquea solo a la tarea que lo llama por un intervalo expresado en ticks; no garantiza un período exacto de 20 ms. Para una cadencia periódica, `vTaskDelayUntil()` permite referirse a un instante anterior en vez de sumar el tiempo de ejecución a cada espera.

## 2. Planificador, estados y núcleos

El planificador elige la tarea **lista** de mayor prioridad que puede ejecutarse en el núcleo disponible. Una tarea urgente que deja de esperar puede desplazar a otra de menor prioridad. Si una tarea de alta prioridad nunca se bloquea ni cede el procesador, puede dejar sin CPU a otras de menor prioridad que dependan del mismo núcleo.

| Estado | Qué significa | Ejemplo |
|---|---|---|
| Running | Está ejecutándose en un núcleo | Lee el GPIO del botón |
| Ready | Puede ejecutarse, pero espera CPU | Terminó su espera y otra tarea ocupa el núcleo |
| Blocked | Espera un evento o un intervalo | Está en `vTaskDelay()` o esperando un dato en una cola |
| Suspended | Está pausada explícitamente | No vuelve hasta que otra parte del programa la reanuda |

Cada tarea tiene una **pila** propia para sus llamadas y variables locales. `xTaskCreate()` crea una tarea sin fijarla a un núcleo en el FreeRTOS del ESP32; `xTaskCreatePinnedToCore()` permite fijar su afinidad. En el **ESP32 clásico** de dos núcleos, el esquema habitual de la presentación muestra tareas de sistema y comunicación inalámbrica en el núcleo 0 (`PRO_CPU`) y `setup()`/`loop()` en el núcleo 1 (`APP_CPU`). No es una regla para todas las placas o configuraciones: ESP32-S2 y ESP32-C3 son ejemplos de un solo núcleo.

## 3. Cola para pasar datos; mutex para compartir un recurso

| Si necesitás… | Usá… | Ejemplo |
|---|---|---|
| Entregar un valor de una tarea a otra | **Cola** (`QueueHandle_t`) | El sensor produce lecturas y otra tarea las muestra |
| Evitar que dos tareas usen el mismo recurso a la vez | **Mutex** | Dos tareas comparten el bus I2C para un sensor y una LCD |

**Cola.** `xQueueCreate(longitud, tamaño_del_elemento)` reserva espacio para una cantidad limitada de elementos y devuelve un identificador. `xQueueSend()` copia el elemento a la cola y `xQueueReceive()` extrae el más antiguo cuando se envía al final (FIFO). Si se encola un `float`, se copia su valor; si se encola un puntero, se copia el puntero, no el objeto que señala. Definí qué hacer cuando la cola está llena o vacía: esperar hasta un límite, descartar una lectura o informar el problema.

**Mutex.** Las tareas que comparten el bus deben usar el mismo mutex. La tarea pide acceso con `xSemaphoreTake()`, usa el bus solo si lo obtuvo y lo libera con `xSemaphoreGive()`, incluso si la operación falla. Protegé la transacción completa, pero no mantengas el mutex tomado durante esperas ajenas a ella. Los núcleos separados no reemplazan esta coordinación.

## 4. Cómo se combina con UART, I2C y SPI

FreeRTOS decide **cuándo corre una tarea**; la interfaz decide **cómo viajan sus datos**. En un proyecto, una tarea puede leer un sensor por I2C y mandar la temperatura por una cola a otra que actualiza la LCD. Si ambas tareas acceden al mismo I2C, la cola comunica el dato y el mutex protege las transacciones: hacen trabajos distintos.

| Interfaz | Cuándo elegirla | Apunte |
|---|---|---|
| UART | Consola de depuración o GPS; dos equipos sin reloj compartido | [Parte 1](Semana7_Parte1.md) |
| I2C | Varios sensores, RTC o LCD por dos líneas; revisá direcciones y pull-ups | [Parte 2](Semana7_Parte2.md) |
| SPI | Pantalla TFT o microSD, cuando importa la tasa de transferencia y hay pines para CS | [Parte 3](Semana7_Parte3.md) |

**Ejercicio.** Querés leer un botón mientras parpadea un LED y guardar mediciones en una microSD. Separá el botón y el LED de la escritura; pasá las mediciones al escritor por una cola y usá SPI para la tarjeta. Si la cola se llena durante una escritura lenta, aplicá la política que definiste para el proyecto en lugar de suponer que todas las mediciones entran.

**Fuente:** *RTOS y Desarrollo de Proyectos Embebidos*, presentación de la semana 7, diapositivas 3–9 (FreeRTOS) y 10–23 (interfaces seriales).

[Anterior: SPI](Semana7_Parte3.md) · [Índice de la unidad](README.md)
