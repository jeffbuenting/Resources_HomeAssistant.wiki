# Aeotec WallMote Quad
- **Manual**: https://aeotec.freshdesk.com/support/solutions/articles/6000162392-wallmote-quad-user-guide-

- this **blueprint** makes configuring simple: https://community.home-assistant.io/t/zwavejs-aeon-labs-aeotec-zw130-wallmote-quad-all-scenes-supported/290685

# Bond
- how to find IP and token: http://docs-local.appbond.com/#section/Getting-Started/Check-Bond-Version

- **Note**:  I had to use the bond app and open the device to find the token.  the command listed in the link did not find it probably because I did not know what my pin is.

# Centralite temperature and humidity sensor
- **Manual**: https://www.centralite.com/downloads/DataSheet-3SeriesTempSensor.pdf


# Ecolink DWZWAVE2 door sensor
- **Manual**: https://usermanual.wiki/Z-Wave/EcolinkDwzwave2EcoManualRev1.1165950890.pdf

- **Remove from Hub**
  -  Remove battery from sensor 
  - On hub enter zwave exclusion
    - Smartthings Hub
        - Find hub under ZWave devices
        - click hub
        - click three dots
        - zwave utilities
        - exclusion
  - insert battery

- **Remove from Hub**
  - Remove battery from sensor 
  - in Home Assistant
    - Settings
    - Devices
    - Z-Wave JS
    - Configure
    - Devices
    - Add Device
  - insert battery
  - At this point you can rename the device to reflect it's function

# Fibaro Multi Sensor
- **Manual**: https://manuals.fibaro.com/content/manuals/en/FGMS-001/FGMS-001-EN-T-v2.1.pdf

- to include/exclude press the button 3 times really fast.
  - the face will turn blue if you did it correctly.

# Leviton DZA15 Switch
- **Manual**: https://www.leviton.com/en/docs/DI-000-DZS15-02A-W.PDF

# Leviton DZ15S-2AW switch
- **Manual**: https://www.leviton.com/en/docs/DI-000-DZ15S-02A-W.pdf

- **Remove from Hub**
  - Place switch in programming mode
    - Press and hold the top of the paddle for 7 seconds until the light turns amber
  -  On hub enter zwave exclusion
    - Smartthings Hub
        - Find hub under ZWave devices
        - click hub
        - click three dots
        - zwave utilities
        - exclusion
  - click button on device

# Leviton DZPA1-2BW plug
- **Manual**: https://www.leviton.com/en/docs/DI-000-DZPA1-02B-W.pdf

- **Remove from Hub**
  - place plug in programming mode
    - Press and hold button for 7 seconds -- light turns amber
  - On hub enter zwave exclusion
    - Smartthings Hub
        - Find hub under ZWave devices
        - click hub
        - click three dots
        - zwave utilities
        - exclusion
  - click button on device

- **add to Home Assistant**
  - Place plug in Programming mode
    - Press and hold button for 7 seconds -- light turns amber
  - in Home Assistant
    - Settings
    - Devices
    - Z-Wave JS
    - Configure
    - Devices
    - Add Device
  - Click Button on Device
  - At this point you can rename the device to reflect it's function
