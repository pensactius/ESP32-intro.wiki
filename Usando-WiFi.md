Ahora que ya sabemos lo básico para trabajar, vamos a realizar algunos experimentos más interesantes. Cuando instalas las placas ESP32 en el IDE de Arduino se instalan también una serie de ejemplos que ilustran cómo usar diferentes características de la ESP32.

Usaremos algunos de estos ejemplos, comenzando por los que usan la WiFi.

# WiFi con ESP32
Tanto el chip ESP32 como el ESP8266 soportan WiFi en la banda de 2.4 GHz. Soporta protocolos 802.11 b/g/n con una velocidad máxima de transferencia de 150 Mbps.

El dispositivo puede ajustar la potencia de transmisión hasta 20.5 dBm, al usar menos potencia consumirá menos ya que la WiFi puede consumir bastante corriente.

# Modos WiFi
El ESP32 puede trabajar en diferentes modos WiFi.

# Modo Estación - Station (STA) Mode
En el modo STA, el ESP32 actúa como una estación WiFi o cliente como se ilustra a continuación:

![ESP32 STA Mode](https://i2.wp.com/dronebotworkshop.com/wp-content/uploads/2020/04/esp32-wifi-sta-mode.jpeg?w=768&ssl=1)

En este modo el ESP32 necesita saber el SSID (nombre de la red WiFi) y la contraseña para acceder a la red WiFi.

El router asigna una dirección de red IP al ESP32 mediante el protocolo DHCP interno del router. Entonces podremos acceder al ESP32 mediante esa IP asignada. También es posible asignarle una IP fija, lo que puede ser útil si lo estamos usando como servidor web.

# Punto de Acceso - Soft Access Point (AP) Mode
En el modo AP o Soft Access Point, el ESP32 provee de conexión WiFi a los dispositivos externos. Estos dispositivos pueden ser ordenadores, móviles, tablets o incluso otros ESP32 configurados en modo STA.

![](https://i2.wp.com/dronebotworkshop.com/wp-content/uploads/2020/04/esp32-wifi-ap-mode.jpeg?w=768&ssl=1)
