# Dynamic-Wireless-Charging-System
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <ESP8266WiFi.h>
#include <WiFiClientSecure.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

#define TRIG1 D5
#define ECHO1 D6
#define TRIG2 D7
#define ECHO2 D8
#define RELAY_PIN D0

#define THRESHOLD_DISTANCE 20  // Distance threshold in cm

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);
const char* ssid = "12"; //--> Your wifi name or SSID.
const char* password = "123456789"; //--> Your wifi password.

 
//----------------------------------------Host & httpsPort
const char* host = "script.google.com";
const int httpsPort = 443;
//----------------------------------------
 
WiFiClientSecure client; //--> Create a WiFiClientSecure object.
 
String GAS_ID = "AKfycbxP623txdut1dqYeiAm5FbVSloVf4ETsi-FPvFPswvrTF5Wk2Vz0wGKTaYahIKLUJYUsw";
// Multiplexer settings
long measureDistance(int trigPin, int echoPin) {
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    
    long duration = pulseIn(echoPin, HIGH);
    long distance = duration * 0.034 / 2; // Convert to cm
    return distance;
}

void setup() {
    Serial.begin(115200);
WiFi.begin(ssid, password); //--> Connect to your WiFi router
  Serial.println("");
//   digitalWrite(ON_Board_LED, HIGH); //--> Turn off the On Board LED when it is connected to the wifi router.
  Serial.println("");
  Serial.print("Successfully connected to : ");
  Serial.println(ssid);
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
  Serial.println();
  Serial.print("Connecting");
  while (WiFi.status() != WL_CONNECTED) {
    Serial.print(".");

    //----------------------------------------
  }
  delay(1000);
    Serial.println("");
  Serial.print("Successfully connected to : ");
  Serial.println(ssid);
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
  Serial.println();
 client.setInsecure();
    pinMode(TRIG1, OUTPUT);
    pinMode(ECHO1, INPUT);
    pinMode(TRIG2, OUTPUT);
    pinMode(ECHO2, INPUT);
    pinMode(RELAY_PIN, OUTPUT);
    
    digitalWrite(RELAY_PIN, HIGH);  // Ensure relay is off initially

    if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
        Serial.println(F("SSD1306 allocation failed"));
        for (;;);
    }
    
    display.clearDisplay();
    display.setTextSize(1);
    display.setTextColor(WHITE);
    display.setCursor(10, 10);
    display.println("Ultrasonic Ready");
    display.display();
    delay(2000);
    
}

void loop() {
    long distance1 = measureDistance(TRIG1, ECHO1);
    long distance2 = measureDistance(TRIG2, ECHO2);
    
    Serial.print("Sensor 1: ");
    Serial.print(distance1);
    Serial.print(" cm, Sensor 2: ");
    Serial.print(distance2);
    Serial.println(" cm");
    
    display.clearDisplay();
    display.setCursor(0, 20);
    display.print("Sensor 1: ");
    display.print(distance1);
    display.println(" cm");
    display.print("Sensor 2: ");
    display.print(distance2);
    display.println(" cm");

    if (distance1 <= THRESHOLD_DISTANCE || distance2 <= THRESHOLD_DISTANCE) {
        digitalWrite(RELAY_PIN, LOW);
        display.setCursor(0, 40);
        display.println("Relay ON!");
    } else {
        digitalWrite(RELAY_PIN, HIGH);
        display.setCursor(0, 40);
        display.println("Relay OFF!");
    }
    // sendData(distance1,distance2);
    display.display();
    delay(500);
}

void sendData(long distance1, long distance2) {
//  Serial.println("==========");
//  Serial.print("connecting to ");
//  Serial.println(host);
//  
  //----------------------------------------Connect to Google host
  if (!client.connect(host, httpsPort)) {
//    Serial.println("connection failed");
    return;
  }
  //----------------------------------------
 
  //----------------------------------------Processing data and sending data

  String url = "/macros/s/" + GAS_ID + "/exec?distance1=" + distance1 + "&distance2=" + distance2;
//  Serial.print("requesting URL: ");
//  Serial.println(url);
 
  client.print(String("GET ") + url + " HTTP/1.1\r\n" +
         "Host: " + host + "\r\n" +
         "User-Agent: BuildFailureDetectorESP8266\r\n" +
         "Connection: close\r\n\r\n");
 
//  Serial.println("request sent");
  //----------------------------------------
 
  //----------------------------------------Checking whether the data was sent successfully or not
  while (client.connected()) {
    String line = client.readStringUntil('\n');
    if (line == "\r") {
//      Serial.println("headers received");
      break;
    }
  }
  String line = client.readStringUntil('\n');
  if (line.startsWith("{\"state\":\"success\"")) {
//    Serial.println("esp8266/Arduino CI successfull!");
  } else {
//    Serial.println("esp8266/Arduino CI has failed");
  }
//  Serial.print("reply was : ");
//  Serial.println(line);
//  Serial.println("closing connection");
//  Serial.println("==========");
//  Serial.println();
  //----------------------------------------
}
