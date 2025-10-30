#include <BluetoothSerial.h>
BluetoothSerial SerialBT;

// ---- Motor Pins (L298N) ----
#define ENA 14
#define IN1 27
#define IN2 26
#define IN3 25
#define IN4 33
#define ENB 32

// ---- Line Follower (TCRT5000 5-channel) ----
#define L_SENSOR 34
#define M_SENSOR 35
#define R_SENSOR 39

// ---- Ultrasonic Sensor ----
#define TRIG 18
#define ECHO 19

// ---- Mode select ----
int mode = 0; // 0 = Manual (Bluetooth), 1 = Auto Line + Obstacle

// ---- Function prototypes ----
void forward();
void backward();
void left();
void right();
void stopCar();
int getDistance();

void setup() {
  Serial.begin(115200);
  SerialBT.begin("ESP32_CAR"); // Bluetooth name

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);

  pinMode(L_SENSOR, INPUT);
  pinMode(M_SENSOR, INPUT);
  pinMode(R_SENSOR, INPUT);

  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);

  stopCar();
  Serial.println("✅ Car Ready! Waiting for Bluetooth...");
}

void loop() {
  // ---- Bluetooth Control Mode ----
  if (mode == 0) {
    if (SerialBT.available()) {
      char command = SerialBT.read();
      Serial.println(command);

      if (command == 'F') forward();
      else if (command == 'B') backward();
      else if (command == 'L') left();
      else if (command == 'R') right();
      else if (command == 'S') stopCar();
      else if (command == 'A') { mode = 1; SerialBT.println("AUTO MODE ON"); }
    }
  }

  // ---- Auto Mode ----
  else if (mode == 1) {
    int distance = getDistance();
    int leftS = digitalRead(L_SENSOR);
    int midS = digitalRead(M_SENSOR);
    int rightS = digitalRead(R_SENSOR);

    if (distance < 15) {
      stopCar();
      delay(500);
      right();
      delay(600);
    } 
    else {
      // Line following logic
      if (midS == 0 && leftS == 1 && rightS == 1) forward();
      else if (leftS == 0 && midS == 1 && rightS == 1) left();
      else if (rightS == 0 && midS == 1 && leftS == 1) right();
      else stopCar();
    }

    // Bluetooth override
    if (SerialBT.available()) {
      char cmd = SerialBT.read();
      if (cmd == 'M') { mode = 0; SerialBT.println("MANUAL MODE ON"); }
    }
  }
}

// ---- Motor Control Functions ----
void forward() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 200);
  analogWrite(ENB, 200);
}

void backward() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  analogWrite(ENA, 200);
  analogWrite(ENB, 200);
}

void left() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 200);
  analogWrite(ENB, 200);
}

void right() {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  analogWrite(ENA, 200);
  analogWrite(ENB, 200);
}

void stopCar() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);
}

// ---- Ultrasonic Distance ----
int getDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);

  int duration = pulseIn(ECHO, HIGH, 30000);
  int distance = duration * 0.034 / 2;
  return distance;
}
