# Welcome to the WaboveGround wiki!

WaboveGround in its simplest form is a compact sensor array for collecting meteorological data and storing that data to a microSD card.

# Summary
The goal of this project is to utilize a combination of electronics and sensors to solve a problem. Our team developed a sensor pack capable of measuring and recording temperature, pressure, and humidity data that could be coupled with an autonomous vehicle for the purpose of agricultural or environmental research. The project had three main goals: create code able to import and store data, develop a housing system to mount the sensors to a drone, and construct a system capable of accurately gathering environmental data. After testing each component separately as well as a whole, we were able to successfully gather data as outlined in our project goals.

# Design Description
## Supplies
* Arduino Uno
* Adafruit BMP280
* Adafruit HTU21D-F
* Adafruit Micro SD Card Breakout Board

## The Circuit


5V power is needed for both sensors and the breakout board. In our initial development, this was accomplished using a micro USB cable. While integrating into the drone we used the drone voltage output to power the Arduino using a barrel jack. This jack has a regulator that takes the ~12V of input voltage and brings it down to the preferred 5V.

## The Code
```c
// Libraries to include
#include <Wire.h>
#include <SPI.h>
#include <SD.h>
#include <Adafruit_BMP280.h>
#include <Adafruit_HTU21DF.h>

// Creating a file to write data to
File myFile;

// Initializing variables
int num = 1;
int switchPin = 7;
float temp = 0;
float pressure = 0;
float rel_hum = 0;
const int chipSelect = 10;


// Initializing sensors and SD card
Adafruit_BMP280 bmp;
Adafruit_HTU21DF htu = Adafruit_HTU21DF();

void setup() {
  pinMode(switchPin, INPUT_PULLUP);
  
  if (!bmp.begin()) {
    while(1);
  }

  if (!htu.begin()) {
    while(1);
  }

  if(!SD.begin(10)) {
    while(1);
  }

  SD.remove("DataLog.txt");                           // Removing old file to prevent overwrite

  myFile = SD.open("DataLog.txt", FILE_WRITE);        // Opening file to create header

  myFile.print("Reading Number, Temperature (*C), Pressure (Pa), Rel. Humidity (%)"); // Create headings
  myFile.println();
  
  myFile.close();
  // Setting up the BMP280
  bmp.setSampling(Adafruit_BMP280::MODE_NORMAL,       // Operating Mode
                    Adafruit_BMP280::SAMPLING_X2,     // Temp. oversampling
                    Adafruit_BMP280::SAMPLING_X16,    // Pressure oversampling
                    Adafruit_BMP280::FILTER_X16,      // Filtering
                    Adafruit_BMP280::STANDBY_MS_500); // Standby time
}

void loop() {
  myFile = SD.open("DataLog.txt", FILE_WRITE);        // Open file to write data too

  if(digitalRead(7) == LOW) {                         // If switch is in "on" position
    temp = bmp.readTemperature();                     // Take readings and store to correseponding variables
    pressure = bmp.readPressure();
    rel_hum = htu.readHumidity();

    myFile.print(num);                                // Prints the reading number to correlate to a time stamp
    myFile.print(",");
    
    myFile.print(temp);
    myFile.print(",");
        
    myFile.print(pressure);
    myFile.print(",");
    
    myFile.println(rel_hum);

    num = num + 1;                                    // Simple counter 
  }
  
  myFile.close();                                     // Close file to remove card 
    
  delay(1000);                                        // Sampling interval
  
}
```