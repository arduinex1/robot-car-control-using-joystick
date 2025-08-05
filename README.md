# robot-car-control-using-joystick
4 DC motors hain (like for a 4-wheel robot car), aur aap use kar
 rahe ho Adafruit Motor Shield v1, to usme M1, M2, M3, aur M4 ports
 hote hain — har ek motor ke liye alag.

Ab main aapko code de raha hoon jisme:

M1 & M2 = Left side motors

M3 & M4 = Right side motors

Joystick se control hoga:

Forward

Backward

Left (left motors slow or reverse, right motors fast)

Right (right motors slow or reverse, left motors fast)

✅ Wiring:
Joystick

VRx → A0

VRy → A1

VCC → 5V

GND → GND

Motors

Left Front Motor → M1

Left Rear Motor → M2

Right Front Motor → M3

Right Rear Motor → M4

📦 Libraries Required

#include <AFMotor.h>

joystick ka SW (switch) Arduino ke pin 13 se connect ho, aur jab joystick press ho to pin 13 HIGH ho jaye (LED blink ya kuch aur kare).

But actually:

⚠️ Joystick SW pin is input, not output.
So you should read it (not write to it). It goes LOW (0) when pressed.

Toh SW pin ko Arduino ke kisi digital input pin (jaise pin 2) par connect karo.

✅ Correct Wiring:
Joystick SW pin → D2 (digital pin 7)

And use internal pull-up (no need for external resistor)
