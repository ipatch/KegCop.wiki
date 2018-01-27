## Objective
To communicate an Arduino microcontroller to an iPhone 3GS using serial communication.

## Requirements
* iOS device (jailbroken)
* Arduino
* Dock connector
* cable 24 gauge (preferred)
* soldering iron
* solder flux
* PATIENCE

## Useful Links
* [iDevice Dock Connector pin outs](http://pinouts.ru/PortableDevices/ipod_pinout.shtml)
* [A nice 👍 blog post about iPhone serial comm](https://hcgilje.wordpress.com/2010/02/15/iphone-serial-communication/)
* [Video 📹 explaining build of custom iPhone cable](https://mp3.wonderhowto.com/how-to/build-custom-ipod-iphone-cable-245145/)
* [Setting up minicom on an iPhone](http://www.ohscope.com/2009/02/24/serial-port-on-iphone-with-minicom/)
* [StackExchange Question I asked](https://electronics.stackexchange.com/questions/35979/why-isnt-iphone-minicom-reading-serial-data-from-arduino)
* [YouTube - iPhone serial to arduino](https://www.youtube.com/watch?v=5wgSThF9Ueg)

## Setup
* iDevice - iPhone 3GS - iOS 5.1.1 - jailbreak - Absinthe
* Arduino Duemilanova
### Wiring
* I have a wire going from the TX on the Arduino going to a breadboard.
* I have a wire going from the GND on the Arduino to the breadboard.
* I am using two resistors to create a voltage divider outputting a voltage of ~ 3VDC
* pin 13 is hooked up to the ~ 3VDC, and pin 15 on the dock connector is hooked up to GND.
* the Arduino has RX / TX pins which send and receive TTL serial data

## Arduino Sketch
```c
void setup() {
  Serial.begin(9600);
}

void loop() {  
  Serial.println("Hello World!");
  delay(1000);
}
```

## Soldering - Dock Connector
> ⚠️  I'd recommend having a _3rd hand_, _sheet of paper_, and _masking tape_.
<!-- insert image -->



