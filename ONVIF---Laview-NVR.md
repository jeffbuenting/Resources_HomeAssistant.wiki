



# TroubleShooting

- Home Assistant, after a reboot, can't log into NVR.
  - log shows: 
    ``` 
    Logger: homeassistant.components.onvif
    Source: components/onvif/device.py:99
    Integration: ONVIF (documentation, issues)
    First occurred: August 16, 2022 at 9:13:40 PM (1 occurrences)
    Last logged: August 16, 2022 at 9:13:40 PM

    The date/time on Laview NVR (UTC) is '2022-08-17 02:13:27+00:00', which is different from the system '2022-08-17 01:13:36.764711+00:00', this could 
    lead to authentication issues 
    ```
  - notice the 1 hour difference. I have seen 2 hours difference as well. There is a known issue with the ONVIF integration with HA (https://github.com/home-assistant/core/issues?q=is%3Aissue+is%3Aopen+label%3A%22integration%3A+onvif%22).  Currently the only fix I have found is to adjust the DST on the NVR and be patient. Try to uncheck / check DST on the NVR and click save.  watch the time.  it will chance each time you click save.  Click save until it is correct. The change takes awhile for HA to see.  


##### Note:
- Cameras take a few minutes to be added.  Once they are, only the first one is enabled.  Enable the others and rename as needed.
