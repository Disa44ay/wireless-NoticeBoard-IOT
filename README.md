# Wireless Notice Board

A Wi-Fi notice board built with an ESP8266 and a 16x2 LCD. Type a message on a web page and it appears on the display. When there is no new message, the board shows the current time and date.

## Features

- Send a message from a browser on the same Wi-Fi network
- Choose how many times the message repeats, from 1 to 10
- Long messages scroll, and short ones stay still
- A buzzer sounds when a message arrives
- The clock syncs over the internet and uses Bangladesh time (GMT+6)

## How it works

1. The ESP8266 connects to Wi-Fi and shows its IP address on the LCD.
2. The web page sends the message and repeat count to `/submit` on the ESP8266.
3. The board beeps, shows the message, then goes back to the clock.

## Hardware and wiring

You need an ESP8266 board with D1 to D8 pins, a 16x2 LCD and a buzzer.

| Part | ESP8266 pin |
|---|---|
| LCD RS | D1 |
| LCD E | D2 |
| LCD D4, D5, D6, D7 | D5, D6, D7, D8 |
| Buzzer | D3 |
| LCD backlight | D4 |

## Setup

1. Install the ESP8266 board package and the `NTPClient` library in the Arduino IDE.
2. In `displayPr.ino`, set `ssid` and `password` to your own Wi-Fi details.
3. Upload the sketch and note the IP address shown on the LCD.
4. In `script.js`, set `ESP_IP` to that address.
5. Open `index.html` in a browser and send a message.

## Files

| File | Purpose |
|---|---|
| `displayPr.ino` | ESP8266 code for Wi-Fi, web server, LCD, buzzer and clock |
| `index.html`, `style.css`, `script.js` | Web page for sending messages |

## Limits

- The browser and the board must be on the same network.
- There is no login, so anyone on that network can send a message.
- Messages are limited to 50 characters on the web page.
