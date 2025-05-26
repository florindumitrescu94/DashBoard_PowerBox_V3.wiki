
# DashBoard PowerBox V3
The evolution of the DashBoaard PowerBox V2 project
An ASCOM connected power box built with Arduino.

## Capabilities: 

 -5 x 12V fused outputs (you can pick the fuses, 5A should be enough; the MOFSETs support up to 40A and the ACS712 can measure up to 30A total), individually switchable via ASCOM (1 2 and 3 are individually controlled, 4 and 5 are linked)

 -You can rename all outputs as you need, so you can keep track of where each device is plugged in; names are stored in a profile

 -You can chose what to do on disconnect (cut or keep power on the PWM, DC or Ext ports) 

 -Port state is carried over between sessions inside the EEPROM.

 -2 x RCA/Phono outputs for dew heaters, 2.5A max each, PWM controlled via ASCOM in 5% steps.

 -2 x Optocouplers for controlling external devices

 -Dew heater automation based on humidity, dew point and temperature, without needing any dew heater temp probes

 -Dedicated Control Center app, so you can control the power box outside of NINA/APT


***



Environmental conditions sensors:

 -Temperature

 -Relative Humidity

 -Dew point calculation

Power condition sensors:

 -Voltage

 -Current

 -Momentary power usage

 -Total power consumed since connected



![447337045-fa1a87fb-6252-4845-8d0e-0e9f8fe0fbea](https://github.com/user-attachments/assets/07d22f7c-9ff0-42bb-9cb1-f82713de133d)
![447336965-e18eb556-9941-4ef8-9128-08519908c3b6](https://github.com/user-attachments/assets/fc004afa-b011-4413-993a-725261bba0a8)



