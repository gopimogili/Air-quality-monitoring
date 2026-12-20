# Air-quality-monitoring
Monitors air quality using gas sensors and stores results
const int sensorPin = A0;

const int greenLED = 8;
const int yellowLED = 9;
const int redLED = 10;

void setup() {
  Serial.begin(9600);

  pinMode(greenLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(redLED, OUTPUT);

  Serial.println("AIR QUALITY MONITORING SYSTEM");
  Serial.println("--------------------------------");
}

void loop() {
  int airValue = analogRead(sensorPin);

  digitalWrite(greenLED, LOW);
  digitalWrite(yellowLED, LOW);
  digitalWrite(redLED, LOW);

  Serial.print("Sensor Value: ");
  Serial.print(airValue);

  if (airValue < 300) {
    Serial.println(" | Air Quality: GOOD");
    digitalWrite(greenLED, HIGH);
  }
  else if (airValue < 600) {
    Serial.println(" | Air Quality: MODERATE");
    digitalWrite(yellowLED, HIGH);
  }
  else {
    Serial.println(" | Air Quality: POOR");
    digitalWrite(redLED, HIGH);
  }

  delay(1000);
}
