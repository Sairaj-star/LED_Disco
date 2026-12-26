# Lyric LED Disco

A website that shows song lyrics on a virtual LED board in time with the music, and turns them into an Arduino sketch so real LEDs blink along.

## Features
- Word-by-word LED text with beat-reactive colors
- Tap sync for timing each word, plus `.lrc` text support
- Beat detection from your audio file
- Choose 1 to 16 LEDs, with an on-screen preview
- Generates Arduino Uno code to copy into the Arduino IDE
- Calm lights mode for fewer flashes

## Built with
HTML, CSS, JavaScript (Web Audio API, Canvas) and Arduino C++. No build step.

## Run it
Open `index.html` in a browser. An internet connection is only needed for the fonts.

## Use it
1. Choose a song and paste its lyrics, one line per row.
2. Press **Start tap sync** and tap Space as each word is sung. Without this, timing is estimated.
3. Enter the number of LEDs.
4. Press **Make Arduino code**, then **Copy code**, and upload it from the Arduino IDE.
5. Play the song and press the start button at the same moment.

## Wiring (Arduino Uno)
| Part | Pin |
|---|---|
| Word LEDs (in order) | 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, A0, A1, A2, A3, A4, A5 |
| Beat LED | 11 |
| Start button (to GND) | 10 |

Use only as many word LED pins as you have LEDs. Give every LED its own 220 Ω resistor to GND.

## Limitations
- The Arduino replays stored timings and does not listen to the music.
- Each song needs its own upload.
- Lyrics are not detected from audio; you provide them.
