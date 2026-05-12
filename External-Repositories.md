# External repositories used in E11

This page lists software repositories used during the course that aren't bundled in the main `Engin-11` repo. Clone these separately when the relevant lab or project calls for them.

## RadWatch / DoseNet tools (GitLab)

### dosenet-mapping

[gitlab.com/radwatch/dosenet-mapping](https://gitlab.com/radwatch/dosenet-mapping)

GUI software for operating the fully assembled device during lab and final-project data collection. Provides the graphical interface students interact with once the hardware build is complete.

```
git clone https://gitlab.com/radwatch/dosenet-mapping.git
```

### cape_mca

[gitlab.com/alihanks/cape_mca](https://gitlab.com/alihanks/cape_mca)

Driver and basic data acquisition script for the capeMCA CsI spectrometer. Provides the sensor interface class for the detector — the spectrometer counterpart to the Adafruit CircuitPython driver libraries listed below.

```
git clone https://gitlab.com/alihanks/cape_mca.git
```

## Sensor driver libraries (Adafruit CircuitPython, GitHub)

The off-the-shelf sensor boards used in the air-quality / environmental labs rely on Adafruit's CircuitPython driver libraries. Install via `pip install adafruit-circuitpython-<name>` on Raspberry Pi, or include in the CircuitPython bundle for microcontroller targets.

### BME680 — environmental sensor (Week 3, primary)

[github.com/adafruit/Adafruit_CircuitPython_BME680](https://github.com/adafruit/Adafruit_CircuitPython_BME680)

Driver for the BME680 — temperature, humidity, pressure, plus a VOC / gas-resistance channel. Introduced in Week 3 as the default environmental sensor for the lab.

### BME280 — environmental sensor (Week 3, fallback)

[github.com/adafruit/Adafruit_CircuitPython_BME280](https://github.com/adafruit/Adafruit_CircuitPython_BME280)

Driver for the BME280 — temperature, humidity, pressure (no VOC). Used as a drop-in substitute for the BME680 when BME680 boards are out of stock. The I²C interface and code paths are similar enough that the same Week 3 lab activity works with either part with minimal changes.

### PM2.5 — particulate matter (Week 4)

[github.com/adafruit/Adafruit_CircuitPython_PM25](https://github.com/adafruit/Adafruit_CircuitPython_PM25)

Driver for Adafruit's PM2.5 air-quality breakouts (PMS5003 / PMSA003I). Introduced in Week 4 for particulate-matter measurements.

### SCD30 — CO₂ (final-project option)

[github.com/adafruit/Adafruit_CircuitPython_SCD30](https://github.com/adafruit/Adafruit_CircuitPython_SCD30)

Driver for Sensirion's SCD30 NDIR CO₂ sensor. Not part of the core lab sequence — available as an optional add-on for final projects involving CO₂ monitoring.
