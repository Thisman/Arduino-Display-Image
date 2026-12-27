# Arduino Display Image

Drive four 8×8 LED matrices as one **32×8 display**. Send a frame over serial and the Arduino Uno updates all four modules after the last pixel arrives.

![Four 8×8 matrices showing the first frame of the companion editor’s arrows example](assets/readme/matrix.svg)

## Show the first frame

1. Install [LedControl](https://github.com/wayoda/LedControl) and connect four daisy-chained MAX7219 or MAX7221 modules. The sketch uses **DIN → D11**, **CLK → D13** and **CS → D10** on the Uno.
2. Open [Arduino-Display-Image.ino](Arduino-Display-Image.ino), select the board and port, then upload. The display starts blank at the lowest intensity.
3. Close the serial monitor to free the port. In the [companion editor](https://github.com/Thisman/Arduino-Display-Image-App), load `examples/arrows.json` and click **Start Animation**.

## Send your own pixels

Open the port at **250000 baud**. Each frame is 256 ASCII characters. Send the bottom row first, reading each row from left to right. Only `1` lights a pixel. Use `0` for an unlit pixel.

For a single dot in the bottom-left corner, send one `1` followed by 255 zeroes. This JavaScript example assumes `port` is already open.

```js
port.write("1" + "0".repeat(255))
```

Every byte counts. A newline shifts the following frame, so disable line endings. If frames drift, reset the board and start again at the first pixel.

[GPL v3](LICENSE)
