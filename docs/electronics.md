# Electronics

## LEDs on hand

| Type | Quantity | WLED type | Notes |
|---|---|---|---|
| LED strip, 30 LED/m, black | not counted | WS2812B | Cut pieces of about 3.3 x 1 cm, self-adhesive back, pads marked +5V / data / GND. [Photo](../images/hardware/led-strip-30-per-m.jpg) |
| Round modules, black, RGB | 20 | WS2812B | 10 mm diameter. [Photo](../images/hardware/led-round-modules.jpg) |
| Round modules, blue-white, RGBW | 19 | SK6812 RGBW | Separate white LED. Same photo |

Quantities were counted from the photo and LED types were identified visually. The round modules measure about 10 mm in diameter, with a 1 mm PCB and about 2.6 mm total height including the LED.

The strip was preferred for the large star because it is already self-adhesive. Do not mix RGB and RGBW LEDs in one chain, because they use different data formats.

## Wiring

- **Controller:** D1 Mini (ESP8266) with WLED, inside the core if the star is large enough.
- **Supply:** 5 V USB. Only 5 V and GND leave the star.
- **Power:** feed the LEDs and the board's 5V pin separately, so LED current does not pass through the board.
- **Data:** pin D4, with a 330 ohm resistor in series.
- **Capacitor:** 1000 uF, 6.3 V or more, between 5 V and GND near the LEDs.
- **Wire:** 22 AWG for 5 V and GND, 26 AWG for data.
- **Current:** about 60 mA per RGB LED at full white, so roughly 0.9 A for the 15 LEDs of the default star, plus the controller.

Cut the strip through the middle of the pads and follow the arrow for the data direction.

## WLED

- One segment per spike allows independent colours and effects.
- WLED documents a limit of [16 segments on ESP8266](https://kno.wled.ge/features/segments/), enough for the default 14 spikes and just enough for 16.
- The "Breathe" effect gives the pulsing light.
