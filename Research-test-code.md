# Read adc from arduino test
``` const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to
int sensorValue = 0;        // value read from the pot

void setup() {
  Serial.begin(115200);
  analogReadResolution(12);
}

void loop() {
  Serial.println(analogRead(analogInPin));
} 
```

output
```
-
0
2
418
-
0
3
418
-
0
4
419
-
0
5
418
-
0
6
418
-
0
7
419
-
0
8
418
-
0
9
418
-
0
10
418
-
0
11
419
-
0
12
418
```
# Read measure adc freqency from arduino due
```
// These constants won't change. They're used to give names to the pins used:
const int analogInPin = A0;  // Analog input pin that the potentiometer is attached to

int sensorValue = 0;        // value read from the pot

void setup() {
  // initialize serial communications at 9600 bps:
  Serial.begin(115200);

  analogReadResolution(0);
}

void loop() {
  unsigned long old_time;
  unsigned long new_time;
  analogWrite(DAC0, 1500); ///by adding half of the resolution by the DAC
                           ///The wave will also get the bottom half

  for (int resolution = 0; resolution <= 12; resolution++) {
    new_time = millis();
    int counter = 0;
    while ( new_time + 1000 > millis()){
      counter++;
    Serial.print(analogRead(analogInPin));
    }
    Serial.println("-");
    Serial.println(counter);
    Serial.println("-");
  }
}
```
output
```
11795
```
