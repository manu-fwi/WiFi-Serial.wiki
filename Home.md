Welcome to the WiFi-Serial wiki!  

Just a sketch for a Leonardo as an example on how to use WiFiSerial.

**Wiring**: serial1 (pin 0 and 1) of the Leonardo to the TX/RX pins of the Huzzah, connect Leonardo and Huzzah grounds together; pin 5 of Leonardo to pin 5 of Huzzah **using a voltage divider** to convert the 5v signal to 3.3v (**you could fry your Huzzah pin or worse otherwise)**: Leonardo pin 5 to one end of a 4.7k resistor, the other end wired to the Huzzah pin 5 and to one end of a 10k resistor whose other end is connected to ground.

    void setup() {
      // put your setup code here, to run once:
      Serial1.begin(115200);
      Serial.begin(115200);
      while(!Serial);
      pinMode(5,OUTPUT);
      /* Put Huzzah in command mode, this assumes you use pin 5 of the Leonardo
         connected to the Huzzah command pin (pin 5 on Huzzah) */ 
      digitalWrite(5,HIGH);

      // Set SSID
      Serial1.println("S SSID VOO-100775");
     delay(100);
      // Read answer back
      while (Serial1.available())
        Serial.write(Serial1.read());

      // Set password
      Serial1.println("S KEY PUQPMPNS");
      delay(100);
      // Read answer back
      while (Serial1.available())
        Serial.write(Serial1.read());

      // Connect
      Serial1.println("A AP_CONNECT");
      delay(100);
      // Read answer back
      while (Serial1.available())
        Serial.write(Serial1.read());

      //Set remote server IP
      Serial1.println("S REMOTE_IP 192.168.0.21");
      delay(100);
      // Read answer back
      while (Serial1.available())
        Serial.write(Serial1.read());
  
      //Set remote server port
      Serial1.println("S REMOTE_PORT 50000");
      delay(100);
      // Read answer back
      while (Serial1.available())
        Serial.write(Serial1.read());

      // Connect to server
      Serial1.println("A CONNECT");
      delay(100);
      // Read answer back
      while (Serial1.available())
        Serial.write(Serial1.read());

      // Switch to byte strem mode
      digitalWrite(5,LOW);
    }

    void loop() {
      // just pass data around from Serial1 (connected to Huzzah)
     // to Serial (connected to your computer via USB cable and vice-versa
      if (Serial.available()) {
          Serial1.write(Serial.read());
      }
      if (Serial1.available())
        Serial.write(Serial1.read());
    }