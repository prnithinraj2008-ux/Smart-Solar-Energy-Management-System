# Smart-Solar-Energy-Management-System
An Arduino-based Smart Solar Energy Management System for solar power monitoring , battery management ,and automatic load control using INA219, LCD , relay , and Bluetooth.
coding 
#include <LiquidCrystal.h>

// LCD: RS, E, D4, D5, D6, D7
LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

// Simulated sensors
const int solarPin = A0;
const int batteryPin = A1;
const int currentPin = A2;

// Simulated load LED
const int loadPin = 8;

// Battery thresholds
const float LOW_BATTERY = 11.8;
const float RECOVERY_BATTERY = 12.5;

float solarVoltage;
float batteryVoltage;
float solarCurrent;
float solarPower;

bool loadON = false;
bool autoMode = true;

unsigned long previousTime = 0;
float energyWh = 0;

void setup()
{
  Serial.begin(9600);

  pinMode(loadPin, OUTPUT);
  digitalWrite(loadPin, LOW);

  lcd.begin(16, 2);

  lcd.setCursor(0, 0);
  lcd.print("SMART SOLAR");
  lcd.setCursor(0, 1);
  lcd.print("ENERGY SYSTEM");

  delay(2000);
  lcd.clear();

  previousTime = millis();

  Serial.println("SMART SOLAR SYSTEM");
  Serial.println("Commands: S, A, 1, 0");
}

void readSensors()
{
  int s = analogRead(solarPin);
  int b = analogRead(batteryPin);
  int c = analogRead(currentPin);

  // Potentiometers simulate sensor values
  solarVoltage = s * (20.0 / 1023.0);
  batteryVoltage = b * (15.0 / 1023.0);
  solarCurrent = c * (2.0 / 1023.0);

  solarPower = solarVoltage * solarCurrent;
}

void controlLoad()
{
  if (batteryVoltage <= LOW_BATTERY)
  {
    loadON = false;
  }
  else if (autoMode &&
           batteryVoltage >= RECOVERY_BATTERY)
  {
    loadON = true;
  }

  digitalWrite(loadPin, loadON ? HIGH : LOW);
}

void displayLCD()
{
  lcd.setCursor(0, 0);
  lcd.print("PV:");
  lcd.print(solarVoltage, 1);
  lcd.print("V ");

  lcd.print(solarCurrent, 1);
  lcd.print("A ");

  lcd.setCursor(0, 1);
  lcd.print("BAT:");
  lcd.print(batteryVoltage, 1);
  lcd.print("V ");

  lcd.print(loadON ? "ON " : "OFF");
}

void sendData()
{
  Serial.print("Solar Voltage: ");
  Serial.print(solarVoltage);
  Serial.println(" V");

  Serial.print("Solar Current: ");
  Serial.print(solarCurrent);
  Serial.println(" A");

  Serial.print("Solar Power: ");
  Serial.print(solarPower);
  Serial.println(" W");

  Serial.print("Battery: ");
  Serial.print(batteryVoltage);
  Serial.println(" V");

  Serial.print("Energy: ");
  Serial.print(energyWh);
  Serial.println(" Wh");

  Serial.print("Load: ");
  Serial.println(loadON ? "ON" : "OFF");

  Serial.println("----------------");
}

void loop()
{
  readSensors();

  controlLoad();

  unsigned long now = millis();

  energyWh += solarPower *
              (now - previousTime) / 3600000.0;

  previousTime = now;

  displayLCD();

  if (Serial.available())
  {
    char command = Serial.read();

    if (command == 'A' || command == 'a')
    {
      autoMode = true;
      controlLoad();
      Serial.println("AUTO MODE");
    }

    else if (command == '1')
    {
      autoMode = false;

      if (batteryVoltage > LOW_BATTERY)
        loadON = true;

      controlLoad();
    }

    else if (command == '0')
    {
      autoMode = false;
      loadON = false;
      controlLoad();
    }

    else if (command == 'S' || command == 's')
    {
      sendData();
    }
  }

  delay(500);
}
