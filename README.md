# Laboratory Activity: Button-Controlled LED Brightness

## Overview

This activity uses Example 6 as a starting point to control LED brightness using a potentiometer and a push button. The button acts as an enable switch, allowing brightness control only while it is held down.

The program is organized into separate input, processing, and output functions. When the button is released, the LED turns OFF regardless of the potentiometer position.

## Objectives

- Understand how digital and analog inputs work.
- Use a push button to enable and disable brightness control.
- Convert raw ADC readings into PWM duty values.
- Organize the program using separate input, processing, and output functions.
- Test the circuit under different button and potentiometer conditions.

## Components Used

- ESP32 development board
- Push button
- Potentiometer (10 kΩ)
- LED
- 220Ω or 330Ω resistor
- Breadboard
- Jumper wires
- USB cable

## Circuit Connections

| Component | ESP32 Pin |
|---|---|
| Push button | GPIO18 |
| Potentiometer middle terminal | GPIO34 |
| Potentiometer left terminal | 3.3V |
| Potentiometer right terminal | GND |
| LED anode through resistor | GPIO19 |
| LED cathode | GND |

The button uses the internal pull-up resistor, so it reads HIGH when released and LOW when pressed. The potentiometer acts as a voltage divider, providing an analog input to GPIO34.

The LED is connected to GPIO19 through a current-limiting resistor.

## How It Works

The program has three main functions:

- **Input function:** Reads the button state and potentiometer value.
- **Processing function:** Checks whether the button is held and converts the raw potentiometer reading into a PWM duty value.
- **Output function:** Controls the LED brightness based on the processed values.

The button uses a Boolean variable to represent whether brightness control is enabled. The potentiometer provides a numeric reading from 0 to 4095, which is scaled into a PWM duty value from 0 to 255.

When the button is held, the LED brightness changes according to the potentiometer position. When the button is released, the LED turns OFF.

## Source Code

```cpp
const int buttonPin = 18;
const int potPin = 34;
const int ledPin = 19;

const int pwmFrequency = 5000;
const int pwmResolution = 8;

bool brightnessEnabled = false;
int rawValue = 0;
int dutyValue = 0;

// Reads the button and potentiometer
void readInputs() {
  brightnessEnabled = (digitalRead(buttonPin) == LOW);
  rawValue = analogRead(potPin);
}

// Converts the raw ADC value into PWM duty
int scaleToDuty(int raw) {
  return map(raw, 0, 4095, 0, 255);
}

// Processes the input readings
void processInputs() {
  dutyValue = scaleToDuty(rawValue);
}

// Controls the LED output
void updateOutputs() {
  if (brightnessEnabled) {
    analogWrite(ledPin, dutyValue);
  } else {
    analogWrite(ledPin, 0);
  }
}

void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);

  analogWriteResolution(ledPin, pwmResolution);
  analogWriteFrequency(ledPin, pwmFrequency);

  analogWrite(ledPin, 0);
}

void loop() {
  readInputs();
  processInputs();
  updateOutputs();
}
```

## Constants, Boolean State, and Numeric Readings

**Constants** define the GPIO pins, PWM frequency, and PWM resolution. These values remain unchanged while the program runs.

**Boolean state** is used to determine whether brightness control is enabled. The variable `brightnessEnabled` becomes `true` when the button is pressed and `false` when released.

**Numeric readings** come from the potentiometer. The raw ADC value is converted into a PWM duty value using the `scaleToDuty()` function.

The scaling calculation is:

`Duty = (Raw ADC / 4095) × 255`

A raw value of 0 produces a duty of 0, while a raw value of 4095 produces a duty of 255.

## Required Tests

| Test | Expected Behavior | Observed Behavior |
|---|---|---|
| Reset with button released | LED remains OFF | |
| Hold the button | Brightness control is enabled | |
| Rotate knob while held | LED brightness changes | |
| Release the button | LED turns OFF | |
| Rotate knob while released | LED remains OFF | |

## Brightness Measurements

Record the raw potentiometer reading and corresponding PWM duty at three different positions while holding the button.

| Knob Position | Raw ADC Reading | PWM Duty (0–255) | Expected LED Brightness | Observed Brightness |
|---|---|---|---|---|
| Low | | | Low | |
| Middle | | | Medium | |
| High | | | High | |

## Circuit Diagram / Wiring Photo

The diagram below shows the ESP32 connections for the button-controlled LED brightness activity.

![Labeled Lab 5 wiring diagram](<img width="1536" height="1024" alt="ESP32 Button-Controlled LED Brightness Circuit" src="https://github.com/user-attachments/assets/d3beb622-4dfc-4ca1-a8a6-0b03a13e4020" />
)
## Results and Discussion

The LED is expected to remain OFF when the button is released, even if the potentiometer is rotated. When the button is held, the LED brightness should increase or decrease according to the potentiometer position.

The program separates input reading, processing, and output control to make the code easier to understand and maintain. The `scaleToDuty()` function converts the raw analog reading into a PWM duty value that controls the LED brightness.

## Conclusion

This activity demonstrates how a push button can be used to enable and disable analog brightness control. The potentiometer provides the brightness setting, while the button determines whether the output is active. The organized program and scaling function make the system easier to test and understand.

 ## Photos and Demonstration Video
- **Button-controlled LED demonstration:** [Watch demonstration video]((https://drive.google.com/file/d/1K7HBayQmxtgDC-yezCQZd-z_DTVcv4fm/view?usp=drive_link))

## Submission Checklist

- [ ] Organized source code
- [ ] Labeled circuit diagram or wiring photo
- [ ] Demonstration of button-controlled brightness
- [ ] Completed required test table
- [ ] Completed low, middle, and high brightness table
- [ ] Expected-versus-observed results
