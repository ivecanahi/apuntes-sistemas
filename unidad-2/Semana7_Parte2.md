# Parte 2 · I2C: un bus para varios dispositivos

> Semana 7 · Unidad 2 · Sistemas Digitales · Universidad Nacional de Loja  
> **Objetivo:** seguir una transferencia I2C y explicar cómo varios dispositivos comparten dos líneas.

## 1. El bus: SDA, SCL y direcciones

**SDA** transporta datos en ambos sentidos, por turnos; **SCL** lleva el reloj. Todos los dispositivos conectan SDA con SDA, SCL con SCL y comparten GND. El controlador inicia la transferencia y selecciona al periférico por su **dirección**, no por un cable aparte.

Una dirección de 7 bits tiene 128 combinaciones; alrededor de 112 se pueden usar normalmente porque algunas están reservadas. Ejemplos: una LCD con adaptador `0x27`, un sensor `0x76` y un RTC `0x68`. Son direcciones de ejemplo: verificá las de tus módulos. Si dos coinciden, se pueden cambiar los puentes de dirección cuando el módulo lo permite.

## 2. Drenaje abierto y resistencias pull-up

Ningún dispositivo fuerza la línea a nivel alto: cada salida puede ponerla en `0` o soltarla. Una resistencia **pull-up** por línea la lleva al nivel alto cuando todos la sueltan. Si dos dispositivos tiran a `0` al mismo tiempo, no se enfrentan dos salidas que fuerzan niveles opuestos.

En montajes cortos, valores como 4,7–10 kΩ son orientativos; el valor depende de la capacitancia y la velocidad. Revisá si los módulos ya tienen pull-ups y a qué tensión están conectadas: no lleves SDA o SCL a 5 V directamente si están conectadas al ESP32.

## 3. Cómo viaja una escritura

```text
START → [dirección de 7 bits + W=0] → ACK → [dato de 8 bits] → ACK → STOP
```

1. **START:** SDA baja mientras SCL está alto.
2. El controlador envía 7 bits de dirección y el bit R/W (`0` para escribir, `1` para leer).
3. En el noveno pulso, el periférico seleccionado pone SDA en `0` para indicar **ACK**.
4. Cada byte de datos viaja con el **MSB primero** y ocupa 9 pulsos: 8 de datos y uno de ACK/NACK.
5. **STOP:** SDA sube mientras SCL está alto.

Durante los bits de datos, SDA se mantiene estable mientras SCL está alto y cambia cuando SCL está bajo. START y STOP son las excepciones. Si quien recibe no baja SDA en el noveno pulso, queda en `1`: **NACK**. Un NACK después de la dirección puede indicar que nadie respondió; en una lectura, el controlador normalmente envía NACK tras el último byte para indicar que no quiere más.

## 4. I2C en el ESP32 y en la LCD

El ESP32 clásico tiene dos controladores I2C de hardware. En el DevKit V1, Arduino suele usar **GPIO21 (SDA)** y **GPIO22 (SCL)** con `Wire`; los pines se pueden configurar al iniciar el bus. El modo estándar usa **100 kHz** y el rápido, **400 kHz**. Cables más largos y módulos adicionales suman capacitancia y ralentizan la subida de la señal.

La LCD del curso no habla I2C por sí sola. El **PCF8574** recibe el byte por I2C y lo refleja en sus ocho pines de E/S, que el adaptador conecta a las señales paralelas del controlador **HD44780**. Son comunes los módulos con `0x27` (PCF8574) o `0x3F` (PCF8574A). El potenciómetro del módulo ajusta el contraste, no la comunicación.

**Ejercicio.** Si quedan dos líneas libres y hay que conectar cinco sensores, elegí I2C siempre que los sensores lo soporten y sus direcciones no entren en conflicto: todos comparten SDA y SCL.

**Fuente:** *Semana 7 — Interfaces de comunicación serial: UART, I2C y SPI*, diapositivas 27–37 y 49, Ing. Luis Sinche Cueva.

[Anterior: UART](Semana7_Parte1.md) · [Índice de la unidad](README.md) · [Siguiente: SPI](Semana7_Parte3.md)
