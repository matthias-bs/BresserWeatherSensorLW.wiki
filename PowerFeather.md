# PowerFeather

See [https://www.powerfeather.dev/](https://www.powerfeather.dev/) for hardware and SDK documentation.

## PowerFeather / FeatherWing Stacking

It might be necessary to press the buttons RST and BTN to bring the ESP32S3 in boot mode for flashing, see [Boot Mode Selection](https://docs.espressif.com/projects/esptool/en/latest/esp32s3/advanced-topics/boot-mode-selection.html).

Therefore it is advisable to stack the PowerFeather on top for preserving access to the buttons.

Remember to add headers for the solar power input pins VDC and GND ([Power Input](https://docs.powerfeather.dev/#power-input)).

## Battery Temperature Measurement

A thermistor can be connected between TS and GND ([Special Function](https://docs.powerfeather.dev/#special-function)).

By enabling the charger IC's battery temperature measurement, the charging current will be reduced (eventually to zero) at high or low temperatures. See [ESP32-S3 PowerFeather Capabilities](https://docs.powerfeather.dev/#capabilities) and [BQ25628E datasheet &ndash; Advanced Temperature Profile in Charge Mode](https://www.ti.com/product/BQ25628E) for details.

