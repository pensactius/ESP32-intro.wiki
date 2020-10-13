_(Extraído de [dronebotworkshop.com](https://dronebotworkshop.com/esp32-intro/))_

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

En modo AP el ESP32 puede soportar hasta un máximo de cinco dispositivos externos. Por defecto la IP que tendrá será 192.168.4.1 y proveerá de servicios DHCP a los dispositivos externos conectados. Esta IP por defecto se puede cambiar en caso de provocar colisión con dispositivos existentes.

Esto permite al ESP32 crear su propia red IP, independiente de cualquier red WiFi. Puedes hacer más segura esta red escogiendo un nombre SSID y una contraseña.

# Escaneo de redes WiFi
El primer ejemplo que vamos a ver es el _WiFi Scanner_. Como su nombre indica, este programa escanea las redes WiFi locales. Después muestra los resultados por el monitor serie. Los resultados incluyen el SSID (nombre), intensidad de la señal en dBm y un indicador si la red está protegida.

Puedes encontrar este ejemplo en 

`Archivo/Ejemplos/Ejemplos para ESP32 Dev Module\WiFi\WiFi Scan`
```C++
/*
 *  This sketch demonstrates how to scan WiFi networks.
 *  The API is almost the same as with the WiFi Shield library,
 *  the most obvious difference being the different file you need to include:
 */
#include "WiFi.h"

void setup()
{
    Serial.begin(115200);

    // Set WiFi to station mode and disconnect from an AP if it was previously connected
    WiFi.mode(WIFI_STA);
    WiFi.disconnect();
    delay(100);

    Serial.println("Setup done");
}

void loop()
{
    Serial.println("scan start");

    // WiFi.scanNetworks will return the number of networks found
    int n = WiFi.scanNetworks();
    Serial.println("scan done");
    if (n == 0) {
        Serial.println("no networks found");
    } else {
        Serial.print(n);
        Serial.println(" networks found");
        for (int i = 0; i < n; ++i) {
            // Print SSID and RSSI for each network found
            Serial.print(i + 1);
            Serial.print(": ");
            Serial.print(WiFi.SSID(i));
            Serial.print(" (");
            Serial.print(WiFi.RSSI(i));
            Serial.print(")");
            Serial.println((WiFi.encryptionType(i) == WIFI_AUTH_OPEN)?" ":"*");
            delay(10);
        }
    }
    Serial.println("");

    // Wait a bit before scanning again
    delay(5000);
}
```

El código utiliza la librería WiFi y es bastante fácil de entender. El comando `WiFi.scanNetworks` escanea las redes disponibles y las guarda en un array. Este array es recorrido para producir los resultados.

Carga el código a la placa ESP32, recuerda pulsar BOOT si fuera necesario. Abre el monitor serie (asegurate de configurarlo a 115,200 baudios).

![](https://github.com/pensactius/ESP32-intro/blob/main/wiki/ESP32_wifi_scan.PNG)

Al abrir el monitor serie por primera vez es posible que salga basura, esto es porque la señal serie no se ha sincronizado correctamente. Si pasa esto, simplemente pulsa el botón RESET (o EN) de la placa ESP32.

Deberías ver el escaneo de las redes WiFi disponibles en tu localización.