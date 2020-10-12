_Información extraída de [DroneBot Workshop](https://dronebotworkshop.com/esp32-intro/)_

# Introducción
Cuando pensamos en una placa basada en microcontrolador para nuestros proyectos lo primero que pensamos es en usar Arduino. Es sencilla de usar, barata y ofrece una cantidad de E/S digital y analógica.

Pero Arduino tiene sus limitaciones. Una de ellas es la velocidad, las placas Arduino basadas en AVR corren a 16 MHz. Suficiente para un amplio rango de aplicaciones, pero demasiado lento para otras.

Arduino ofrece un número considerable de E/S digital y analógico que satisfacen la mayoría de necesidades. Pero si queremos añadir WiFi o Bluetooth necesitamos añadir componentes externos.

Es por esto que necesitamos considerar otras placas alternativas a Arduino.

# Introducciendo ESP32
La gama [ESP32](https://www.espressif.com/en/products/hardware/esp32/overview) es en realidad una serie de microcontroladores producidos por Espressif Systems en Shangai. Hay disponibles varios módulos basados en ESP32 de coste muy bajo.

En la figura podemos encontrar el pinout de la placa que veremos: [ESP-WROOM-32](https://es.aliexpress.com/item/4000343057472.html?spm=a2g0s.9042311.0.0.87e463c0axFuLx)
![ESP-WROOM-32 pinout](https://components101.com/sites/default/files/component_pin/ESP32-Pinout.png)

El ESP32 es una actualización del chip [ESP8266](https://www.espressif.com/en/products/hardware/esp8266ex/overview) que es el chip que usa, entre otras placas, la Wemos (ahora conocida como LOLIN) [D1 mini](../../../Wemos-D1-mini/wiki). El ESP32 introduce una serie de mejoras respecto al ESP8266. Ofrece tanto Bluetooth BLE (Bluetooth Low Energy), mientras que el 8266 sólo tiene WiFi (que también tiene el ESP32). Es más rápido y con doble núcleo. Es capaz de operar en modo potencia-ultra-baja, lo que le permite consumir muy poca batería.

Otras características del módulo ESP32:
* Hasta 18 ADC (entradas analógicas) con 12-bit de resolución
* Dos DAC (Digital Analog Converter)
* 10 sensores capacitativos (sensor de contacto)
* Cuatro canales SPI
* Dos interfaces I2C
* Dos interfaces I2S (para audio digital)
* Tres UARTs para comunicaciones serie
* Hasta 8 canales IR de control remoto
* Hasta 16 canales de LED PEM (pulse width modulation)
* Sensor integrado efecto HAL (sensor de campo magnético)
* Pre-amplificador analógico de potencia-ultra-baja

Hay que tener en cuenta que algunos pines del ESP32 comparten las funcionalidades anteriormente mencionadas, así que no todas ellas están disponibles simultáneamente.