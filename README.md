# SENTINEL-X
IoT-based Smart Gas, Fire and Temperature Detection System. SENTINEL X is an IoT-based smart hazard detection prototype built using Arduino Uno and NodeMCU ESP-12E. It monitors gas levels, flame detection, temperature and humidity, activates local alerts, and provides a real-time Wi-Fi dashboard for monitoring.
Arduino Uno code

#include <DHT.h> #include <SoftwareSerial.h>

#define MQ2 A0 #define FLAME 2 #define DHTPIN 3 #define DHTTYPE DHT11 #define BUZZER 8 #define LED 9

SoftwareSerial espSerial(10, 11); DHT dht(DHTPIN, DHTTYPE);

const int gasLimit = 650;

void setup() { Serial.begin(9600); espSerial.begin(9600); dht.begin();

pinMode(FLAME, INPUT); pinMode(BUZZER, OUTPUT); pinMode(LED, OUTPUT);

digitalWrite(BUZZER, LOW); digitalWrite(LED, LOW);

Serial.println("SENTINEL X ONLINE"); }

void loop() { int gas = analogRead(MQ2); int flame = (digitalRead(FLAME) == HIGH) ? 1 : 0;

float temperature = dht.readTemperature(); float humidity = dht.readHumidity();

if (isnan(temperature)) temperature = -1; if (isnan(humidity)) humidity = -1;

bool gasDanger = gas > gasLimit; bool flameDanger = flame == 1; bool temperatureDanger = temperature >= 50; bool danger = gasDanger || flameDanger || temperatureDanger;

digitalWrite(BUZZER, danger ? HIGH : LOW); digitalWrite(LED, danger ? HIGH : LOW);

espSerial.print(gas); espSerial.print(","); espSerial.print(temperature); espSerial.print(","); espSerial.print(humidity); espSerial.print(","); espSerial.println(flame);

Serial.print("Gas: "); Serial.print(gas); Serial.print(" | Temp: "); Serial.print(temperature); Serial.print(" C | Humidity: "); Serial.print(humidity); Serial.print(" % | Flame: "); Serial.print(flame); Serial.print(" | Status: "); Serial.println(danger ? "DANGER" : "SAFE");

delay(1000); }

NodeMCU ESP-12E code

#include <ESP8266WiFi.h> #include <ESP8266WebServer.h> #include <SoftwareSerial.h>

const char* ssid = "SENTINEL_X"; const char* password = "sentinel123";

SoftwareSerial arduinoSerial(D5, D6); ESP8266WebServer server(80);

int gas = 0; float temperature = -1; float humidity = -1; int flame = 0;

bool dataReceived = false; unsigned long lastDataTime = 0;

const char webpage[] PROGMEM = R"rawliteral(

<title>SENTINEL X</title> <style> * { box-sizing:border-box; } body { margin:0; background:#080d14; color:#eaf2ff; font-family:Arial,sans-serif; padding:20px; } header { border-bottom:1px solid #263849; padding-bottom:15px; margin-bottom:25px; } h1 { color:#00e5ff; letter-spacing:4px; } .sub { color:#8294a8; font-size:12px; letter-spacing:2px; } .status { padding:18px; border-radius:12px; background:#14212d; border:1px solid #294052; margin-bottom:20px; text-align:center; } #state { font-size:25px; font-weight:bold; color:#00ff9c; } .grid { display:grid; grid-template-columns:repeat(2,1fr); gap:14px; } .card { background:#111c28; border:1px solid #263849; padding:20px; border-radius:12px; } .card h3 { color:#8294a8; font-size:12px; letter-spacing:2px; } .value { font-size:30px; font-weight:bold; color:#00e5ff; } .unit { font-size:13px; color:#8294a8; } .footer { color:#63768b; text-align:center; margin-top:30px; font-size:12px; } @media(max-width:450px) { .grid { grid-template-columns:1fr; } } </style>
SENTINEL X
SMART HAZARD DETECTION SYSTEM
SYSTEM STATUS
CONNECTING...
Waiting for sensor data
GAS LEVEL
--
Raw reading / 1023
TEMPERATURE
--
Degrees Celsius
HUMIDITY
--
Relative humidity
FLAME SENSOR
--
Detection signal
SENTINEL X | LIVE MONITORING
Educational prototype
<script> async function updateData() { try { const response = await fetch('/data'); const d = await response.json(); document.getElementById('gas').innerText = d.gas; document.getElementById('temp').innerText = d.temperature < 0 ? 'N/A' : d.temperature.toFixed(1) + ' °C'; document.getElementById('humidity').innerText = d.humidity < 0 ? 'N/A' : d.humidity.toFixed(1) + ' %'; document.getElementById('flame').innerText = d.flame == 1 ? 'DETECTED' : 'CLEAR'; const state = document.getElementById('state'); const connection = document.getElementById('connection'); if (!d.online) { state.innerText = 'NO DATA'; state.style.color = '#ffb020'; connection.innerText = 'Check Arduino connection'; } else if (d.danger) { state.innerText = 'DANGER DETECTED'; state.style.color = '#ff4055'; connection.innerText = 'Attention required'; } else { state.innerText = 'SYSTEM SAFE'; state.style.color = '#00ff9c'; connection.innerText = 'Sensors communicating'; } } catch(e) { document.getElementById('state').innerText = 'CONNECTION ERROR'; } } setInterval(updateData,1000); updateData(); </script> )rawliteral";
void readArduino() { while (arduinoSerial.available()) { String line = arduinoSerial.readStringUntil('\n'); line.trim();

if (line.length() == 0) continue;

int comma1 = line.indexOf(',');
int comma2 = line.indexOf(',', comma1 + 1);
int comma3 = line.indexOf(',', comma2 + 1);

if (comma1 < 0 || comma2 < 0 || comma3 < 0)
  continue;

gas = line.substring(0, comma1).toInt();

temperature =
  line.substring(comma1 + 1, comma2).toFloat();

humidity =
  line.substring(comma2 + 1, comma3).toFloat();

flame =
  line.substring(comma3 + 1).toInt();

dataReceived = true;
lastDataTime = millis();
} }

void handleRoot() { server.send_P(200, "text/html", webpage); }

void handleData() { bool online = dataReceived && (millis() - lastDataTime < 5000);

bool danger = online && (gas > 650 || temperature >= 50 || flame == 1);

String json = "{";

json += ""gas":" + String(gas) + ","; json += ""temperature":" + String(temperature,1) + ","; json += ""humidity":" + String(humidity,1) + ","; json += ""flame":" + String(flame) + ","; json += ""online":" + String(online ? "true" : "false") + ","; json += ""danger":" + String(danger ? "true" : "false");

json += "}";

server.send(200, "application/json", json); }

void setup() { Serial.begin(115200);

arduinoSerial.begin(9600); arduinoSerial.setTimeout(50);

WiFi.mode(WIFI_AP); WiFi.softAP(ssid, password);

Serial.println(); Serial.println("SENTINEL X ONLINE");

Serial.print("Wi-Fi IP: "); Serial.println(WiFi.softAPIP());

server.on("/", handleRoot); server.on("/data", handleData);

server.begin(); }

void loop() { readArduino(); server.handleClient(); }

Dashboard access
Wi-Fi: SENTINEL_X
Password: sentinel123
Address: http://192.168.4.1
