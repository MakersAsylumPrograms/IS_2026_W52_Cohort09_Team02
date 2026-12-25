This folder will contain all of your Arduino & other code files.

#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

// =====================================
// SMART GESTURE GLOVE
// Board: XIAO ESP32S3
// =====================================

// PIN CONFIGURATION

#define FLEX1 D0
#define FLEX2 D1
#define FLEX3 D2

#define BUTTON1 D8
#define BUTTON2 D9

#define OLED_SDA D4
#define OLED_SCL D5

// OLED CONFIGURATION

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_ADDRESS 0x3C

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  -1
);

bool oledReady = false;

// FLEX SENSORS

const int flexPins[3] = {
  FLEX1, FLEX2, FLEX3
};

int flexValues[3] = {0, 0, 0};
int baseline[3] = {0, 0, 0};

const int BEND_ON = 250;
const int BEND_OFF = 150;

bool fingerBent[3] = {
  false, false, false
};

// BUTTONS

const int buttonPins[2] = {
  BUTTON1, BUTTON2
};

bool lastRaw[2] = {HIGH, HIGH};
bool buttonState[2] = {HIGH, HIGH};

unsigned long buttonTimer[2] = {0, 0};

const unsigned long DEBOUNCE_MS = 40;

// GLOVE SETTINGS

bool gloveEnabled = true;
int profile = 0;

String gesture = "STARTING";
String candidate = "";
String lastSent = "";

int stableReadings = 0;

const int REQUIRED_READINGS = 5;

// BLE CONFIGURATION

#define SERVICE_UUID \
"12345678-1234-1234-1234-123456789000"

#define CHARACTERISTIC_UUID \
"12345678-1234-1234-1234-123456789001"

BLECharacteristic *gestureCharacteristic = nullptr;

bool connected = false;

// TIMERS

unsigned long lastDisplay = 0;
unsigned long lastSerial = 0;

// =====================================
// BLE CALLBACKS
// =====================================

class MyServerCallbacks : public BLEServerCallbacks {

  void onConnect(BLEServer *server) override {

    connected = true;
    lastSent = "";

    Serial.println("PC CONNECTED");
  }

  void onDisconnect(BLEServer *server) override {

    connected = false;
    lastSent = "";

    Serial.println("PC DISCONNECTED");

    BLEDevice::startAdvertising();
  }
};

// =====================================
// OLED FUNCTION
// =====================================

void displayMessage(
  String line1,
  String line2
) {

  if (!oledReady) return;

  display.clearDisplay();

  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 15);
  display.println(line1);

  display.setCursor(0, 35);
  display.println(line2);

  display.display();
}

// =====================================
// READ FLEX SENSORS
// =====================================

void readFlex() {

  for (int i = 0; i < 3; i++) {

    long total = 0;

    for (int j = 0; j < 5; j++) {

      total += analogRead(flexPins[i]);

      delayMicroseconds(500);
    }

    flexValues[i] = total / 5;
  }
}

// =====================================
// CALIBRATION
// Keep fingers straight at startup.
// =====================================

void calibrateFlex() {

  displayMessage(
    "CALIBRATION",
    "Keep fingers straight"
  );

  Serial.println("CALIBRATING SENSORS");

  long total[3] = {0, 0, 0};

  for (int i = 0; i < 50; i++) {

    readFlex();

    for (int j = 0; j < 3; j++) {

      total[j] += flexValues[j];
    }

    delay(30);
  }

  for (int i = 0; i < 3; i++) {

    baseline[i] = total[i] / 50;

    Serial.print("Sensor ");
    Serial.print(i + 1);
    Serial.print(" baseline: ");
    Serial.println(baseline[i]);
  }

  Serial.println("CALIBRATION COMPLETE");

  displayMessage(
    "CALIBRATION",
    "COMPLETE!"
  );

  delay(1200);
}

// =====================================
// GESTURE DETECTION
// =====================================

String detectGesture() {

  for (int i = 0; i < 3; i++) {

    int difference =
      abs(flexValues[i] - baseline[i]);

    // Hysteresis prevents rapid switching.

    if (!fingerBent[i] &&
        difference >= BEND_ON) {

      fingerBent[i] = true;
    }

    else if (fingerBent[i] &&
             difference <= BEND_OFF) {

      fingerBent[i] = false;
    }
  }

  int code =
    (fingerBent[0] << 2) |
    (fingerBent[1] << 1) |
    fingerBent[2];

  switch (code) {

    case 0:
      return "OPEN_HAND";

    case 1:
      return "FINGER_3_BENT";

    case 2:
      return "FINGER_2_BENT";

    case 3:
      return "FINGER_2_3_BENT";

    case 4:
      return "FINGER_1_BENT";

    case 5:
      return "FINGER_1_3_BENT";

    case 6:
      return "FINGER_1_2_BENT";

    case 7:
      return "ALL_BENT";
  }

  return "UNKNOWN";
}

// =====================================
// STABLE GESTURE RECOGNITION
// =====================================

void updateGesture() {

  String detected = detectGesture();

  if (detected == candidate) {

    stableReadings++;

  } else {

    candidate = detected;
    stableReadings = 1;
  }

  if (stableReadings >= REQUIRED_READINGS) {

    if (gesture != candidate) {

      gesture = candidate;

      Serial.print("GESTURE: ");
      Serial.println(gesture);
    }
  }
}

// =====================================
// BLUETOOTH TRANSMISSION
// =====================================

void sendBLE() {

  if (!connected) return;

  if (!gloveEnabled) return;

  if (gesture == lastSent) return;

  String message =
    "PROFILE:" + String(profile) +
    ",GESTURE:" + gesture;

  gestureCharacteristic->setValue(
    message.c_str()
  );

  gestureCharacteristic->notify();

  Serial.print("BLE SENT: ");
  Serial.println(message);

  lastSent = gesture;
}

// =====================================
// BUTTON DEBOUNCING
// =====================================

void checkButtons() {

  for (int i = 0; i < 2; i++) {

    bool raw = digitalRead(buttonPins[i]);

    if (raw != lastRaw[i]) {

      lastRaw[i] = raw;
      buttonTimer[i] = millis();
    }

    if (millis() - buttonTimer[i] >= DEBOUNCE_MS) {

      if (raw != buttonState[i]) {

        buttonState[i] = raw;

        // Detect button press.

        if (buttonState[i] == LOW) {

          if (i == 0) {

            profile++;

            if (profile > 2) {
              profile = 0;
            }

            lastSent = "";

            Serial.print("PROFILE: ");
            Serial.println(profile);
          }

          if (i == 1) {

            gloveEnabled = !gloveEnabled;

            gesture = gloveEnabled
              ? "WAITING"
              : "DISABLED";

            candidate = "";
            stableReadings = 0;

            lastSent = "";

            Serial.print("GLOVE: ");
            Serial.println(
              gloveEnabled ? "ON" : "OFF"
            );
          }
        }
      }
    }
  }
}

// =====================================
// OLED STATUS
// =====================================

void updateOLED() {

  if (!oledReady) return;

  if (millis() - lastDisplay < 200) return;

  lastDisplay = millis();

  display.clearDisplay();

  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(0, 0);
  display.println("SMART GESTURE GLOVE");

  display.setCursor(0, 13);
  display.print("Bluetooth: ");

  display.println(
    connected ? "ON" : "WAITING"
  );

  display.setCursor(0, 26);
  display.println(gesture);

  display.setCursor(0, 39);
  display.print("Profile: ");
  display.println(profile);

  display.setCursor(0, 52);
  display.print("Status: ");

  display.println(
    gloveEnabled ? "ACTIVE" : "OFF"
  );

  display.display();
}

// =====================================
// SERIAL MONITOR
// =====================================

void debugSensors() {

  if (millis() - lastSerial < 300) return;

  lastSerial = millis();

  Serial.print("F1:");
  Serial.print(flexValues[0]);

  Serial.print(" F2:");
  Serial.print(flexValues[1]);

  Serial.print(" F3:");
  Serial.print(flexValues[2]);

  Serial.print(" Gesture:");
  Serial.println(gesture);
}

// =====================================
// SETUP
// =====================================

void setup() {

  Serial.begin(115200);

  delay(1500);

  Serial.println();
  Serial.println("======================");
  Serial.println("SMART GLOVE STARTING");
  Serial.println("======================");

  analogReadResolution(12);

  for (int i = 0; i < 2; i++) {

    pinMode(buttonPins[i], INPUT_PULLUP);
  }

  // START OLED

  Wire.begin(OLED_SDA, OLED_SCL);

  oledReady = display.begin(
    SSD1306_SWITCHCAPVCC,
    OLED_ADDRESS
  );

  if (oledReady) {

    displayMessage(
      "SMART GLOVE",
      "STARTING..."
    );

    Serial.println("OLED READY");

  } else {

    Serial.println("OLED NOT FOUND");
  }

  // START BLUETOOTH

  BLEDevice::init("Smart Gesture Glove");

  BLEServer *server =
    BLEDevice::createServer();

  server->setCallbacks(
    new MyServerCallbacks()
  );

  BLEService *service =
    server->createService(SERVICE_UUID);

  gestureCharacteristic =
    service->createCharacteristic(
      CHARACTERISTIC_UUID,
      BLECharacteristic::PROPERTY_READ |
      BLECharacteristic::PROPERTY_NOTIFY
    );

  gestureCharacteristic->addDescriptor(
    new BLE2902()
  );

  gestureCharacteristic->setValue("READY");

  service->start();

  BLEAdvertising *advertising =
    BLEDevice::getAdvertising();

  advertising->addServiceUUID(SERVICE_UUID);

  advertising->setScanResponse(true);

  BLEDevice::startAdvertising();

  Serial.println("BLUETOOTH READY");
  Serial.println("Device: Smart Gesture Glove");

  // CALIBRATE FLEX SENSORS

  calibrateFlex();

  gesture = "OPEN_HAND";

  Serial.println("SMART GLOVE READY");
}

// =====================================
// MAIN LOOP
// =====================================

void loop() {

  checkButtons();

  readFlex();

  if (gloveEnabled) {

    updateGesture();

    sendBLE();

  } else {

    gesture = "DISABLED";
  }

  updateOLED();

  debugSensors();

  delay(50);
}
