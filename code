#include <Wire.h>
#include <RTClib.h>
#include <EEPROM.h>

RTC_DS3231 rtc;

// Pins
const int photoPin = A0;
const int greenLedPin = 7;
const int redLedPin = 8;
const int buzzerPin = 9;

// Settings
const int lightThreshold = 500;

// State
bool pillTaken;
bool alarmTriggered = false;
unsigned long alarmStart = 0;

void setup() {
  pinMode(greenLedPin, OUTPUT);
  pinMode(redLedPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);

  Serial.begin(9600);

  if (!rtc.begin()) {
    Serial.println("Couldn't find RTC!");
    while (1);
  }

  // =========================
  // TEST TIME (REMOVE LATER)
  // =========================
  rtc.adjust(DateTime(2026, 7, 1, 11, 54, 50));

  DateTime now = rtc.now();

  pillTaken = (EEPROM.read(0) == 1);

  // New day reset
  if (EEPROM.read(1) != now.day() ||
      EEPROM.read(2) != now.month() ||
      EEPROM.read(3) != (now.year() - 2000)) {

    pillTaken = false;

    EEPROM.update(0, 0);
    EEPROM.update(1, now.day());
    EEPROM.update(2, now.month());
    EEPROM.update(3, now.year() - 2000);

    Serial.println("New day detected.");
  }
}

void loop() {
  DateTime now = rtc.now();

  int lightValue = analogRead(photoPin);

  Serial.print("Time: ");
  Serial.print(now.hour());
  Serial.print(":");
  Serial.print(now.minute());
  Serial.print(":");
  Serial.print(now.second());
  Serial.print("  Light: ");
  Serial.println(lightValue);

  // =========================
  // Pill detection
  // =========================
  if (!pillTaken && lightValue > lightThreshold) {
    pillTaken = true;

    EEPROM.update(0, 1);
    EEPROM.update(1, now.day());
    EEPROM.update(2, now.month());
    EEPROM.update(3, now.year() - 2000);

    Serial.println("Pill taken.");
  }

  // =========================
  // LED logic
  // =========================
  if (pillTaken) {
    digitalWrite(greenLedPin, HIGH);
    digitalWrite(redLedPin, LOW);
  } else {
    digitalWrite(greenLedPin, LOW);
    digitalWrite(redLedPin, HIGH);
  }

  // =========================
  // RELIABLE ALARM (11:55 WINDOW)
  // =========================
  if (!pillTaken &&
      now.hour() == 11 &&
      now.minute() >= 55 &&
      now.minute() <= 56 &&
      !alarmTriggered) {

    alarmTriggered = true;
    alarmStart = millis();

    Serial.println("ALARM START");
  }

  // =========================
  // BUZZER (FULL 60 SECONDS)
  // =========================
  if (alarmTriggered) {

    if (millis() - alarmStart < 60000) {
      digitalWrite(buzzerPin, HIGH);
    } else {
      digitalWrite(buzzerPin, LOW);
      alarmTriggered = false;

      Serial.println("ALARM STOP");
    }
  } else {
    digitalWrite(buzzerPin, LOW);
  }

  // =========================
  // Safety daily reset
  // =========================
  if (now.hour() == 0 && now.minute() == 0) {
    alarmTriggered = false;
  }

  delay(200);
}
