# AstroClock updates

Finished software updates for AstroClock, a desk clock for astrophotographers by Mike Parker.

Clocks check this page once a day, around midday, and install anything newer by themselves. To
update sooner, tap the **i** in the top right corner of the clock, then **Update**. To turn
automatic updates off, tap **Auto** on the same page.

Every update is signed. A clock won't install a file that has been changed, and it goes back to
its previous version if a new one doesn't work.

## Versions

**0.12** (December 31, 2026): The ZIP code page shows the code in use. Updates, forecasts and ZIP
code lookups cope better with slow or dropped connections.

**0.11** (December 31, 2026): The weather banner now shows the best part of the night, such as
"Clear until 4 AM".

## Credits

- Weather: [Open-Meteo.com](https://open-meteo.com/), CC BY 4.0
- Targets: [OpenNGC](https://github.com/mattiaverga/OpenNGC) by Mattia Verga and contributors,
  CC BY-SA 4.0. The clock's version of the list is in [targets.h](targets.h), under the same
  license.
- ZIP codes: [Zippopotam.us](https://zippopotam.us/)
- Built with [Arduino-ESP32](https://github.com/espressif/arduino-esp32),
  [TFT_eSPI](https://github.com/Bodmer/TFT_eSPI),
  [WiFiManager](https://github.com/tzapu/WiFiManager),
  [ArduinoJson](https://arduinojson.org/) and
  [XPT2046_Touchscreen](https://github.com/PaulStoffregen/XPT2046_Touchscreen). Their
  license notices are in [LICENSES.txt](LICENSES.txt).
