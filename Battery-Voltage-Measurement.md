Simplified circuit diagram:

```
 V1         D1                                          
USB o───────►├────┐         ┌───────────┐            
                  │    V3   │ LDO       │            
                  ├─────────┤ Regulator ├───────O 3V3
V2          D2    │         │           │            
BAT o──┬────►├────┘         └───────────┘            
       |                                             
      ┌┴┐                                            
      │ │ R1                                         
      │ │                                            
      └┬┘   V4                                       
       ├─── ADC Input                                
      ┌┴┐                                            
      │ │                                            
      │ │ R2                                         
      └┬┘                                            
       |                                             
      ─┴─                                            
      GND                                            

```

|                           | V1     | V2   | V3   | R1/R2     | Voltage Divider Notes     | V4    |
|---------------------------|--------|------|------|-----------|---------------------------|-------|
| Lilygo TTGO V2.1          | VBUS   | VBAT | 5V   | 100k/100k |                           | IO35  |
| Lilygo T3S3               | VBUS   | VBAT | n.n. | 100k/100k |                           | GPIO1 |
| DFRobot FireBeetle ESP32  | USBVCC | VB   | n.n. | 1M/1M     | connect with 0R resistors | A0    |
| Heltec WiFi LoRa 32 V3    | VUSB   | VBAT | n.n. | 390k/100k | enable with ADC_Ctrl      | GPIO1 |
| Adafruit Feather ESP32    | VBUS   | VBAT | n.n. | 100k/100k |                           | I35   |
| Thingpulse ePulse Feather | VBUS   | VBAT | VBUS | 2.2M/4.7M |                           | IO35  |
| Adafruit Feather RP20240  | VBUS   | VBAT | n.n. | n.a.      | n.a.                      | n.a.  |