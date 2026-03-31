# Wiring
* VCC -> 3.3V
* GND -> GND (G)
* SDA(MOSI) -> pin 10
* SCL(SCK) -> pin 11
* CS -> pin 3
* D/C (DC) -> pin 2
* RST -> pin 1
* BUSY -> pin 4

Always use the UART USB-C connector on the board.

# Arduion IDE setup
* To add the ESP32 boards:
1) File -> Preferences -> Additional Board Manager URLs = Add `https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
2) Go to board manager -> search esp32 (by Espressif Systems) -> Install that package.
* To select the board for upload:
Tools -> Board = ESP32H2 Dev Module
* Library needed:
Tools -> Manage Libraries... = Search and download "GxEPD2"

# Other settings:
* EpaperModule type: GxEPD2_213_B74

# Example test that worked
```
#include <GxEPD2_BW.h>
#include <SPI.h>

// Pins
#define MOSI 10
#define SCK  11
#define CS   3
#define DC   2
#define RST  1
#define BUSY 4


SPIClass spi = SPI;  // explicit

GxEPD2_BW<GxEPD2_213_B74, GxEPD2_213_B74::HEIGHT>
display(GxEPD2_213_B74(CS, DC, RST, BUSY));

void setup()
{
  Serial.begin(115200);

  // SPI
  spi.begin(SCK, -1, MOSI, CS);
  display.epd2.selectSPI(spi, SPISettings(4000000, MSBFIRST, SPI_MODE0));

  Serial.println("SPI OK");

  display.init(115200, true, 2, false);

  Serial.println("DISPLAY INIT OK");

  display.setFullWindow();
  display.setTextColor(GxEPD_BLACK);
  display.setRotation(3);
  display.firstPage();

  do {
    display.fillScreen(GxEPD_WHITE);
    display.setCursor(10, 40);
    display.setTextSize(4);
    display.print("Hello Team");
  } while (display.nextPage());

  Serial.println("DRAW DONE");
}

void loop() {}
```

