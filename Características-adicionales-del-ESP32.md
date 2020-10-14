Al inicio de esta serie comentaba que el ESP32 tiene muchas características adicionales además del WiFi y el Bluetooth.

La mejor forma de aprender acerca de ellas es ejecutando los ejemplos provistos por Espressif, igual que hicimos para ver las características de la WiFi y Bluetooth.

A continuación veremos algunos ejemplos adicionales.

# Simple Time

Una de las características del ESP32 es su reloj interno (Real Time Clock o RTC). El ejemplo `SimpleTime`, que se encuentra el el submenú `ESP32/Time`, muestra como establecer la hora del reloj interno usando NTP (Network Time Protocol o Protocolo de Tiempo por Red) a través de Internet.

```C++
#include <WiFi.h>
#include "time.h"

const char* ssid       = "YOUR_SSID";
const char* password   = "YOUR_PASS";

const char* ntpServer = "pool.ntp.org";
const long  gmtOffset_sec = 3600;
const int   daylightOffset_sec = 3600;

void printLocalTime()
{
  struct tm timeinfo;
  if(!getLocalTime(&timeinfo)){
    Serial.println("Failed to obtain time");
    return;
  }
  Serial.println(&timeinfo, "%A, %B %d %Y %H:%M:%S");
}

void setup()
{
  Serial.begin(115200);
  
  //connect to WiFi
  Serial.printf("Connecting to %s ", ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
      delay(500);
      Serial.print(".");
  }
  Serial.println(" CONNECTED");
  
  //init and get the time
  configTime(gmtOffset_sec, daylightOffset_sec, ntpServer);
  printLocalTime();

  //disconnect WiFi as it's no longer needed
  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);
}

void loop()
{
  delay(1000);
  printLocalTime();
}
```

El programa necesita conectarse a Internet, así que deberás editar el código e introducir los datos de tu conexión WiFi. Es decir en estas líneas:

```C++
const char* ssid       = "YOUR_SSID";
const char* password   = "YOUR_PASS";
```
Deberás cambiar `YOUR_SSID` por el nombre de tu red WiFi y `YOUR_PASS` por el password de tu WiFi.