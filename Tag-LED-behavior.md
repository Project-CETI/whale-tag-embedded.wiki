# Description
If an error occurs at boot the 3 LEDs on the board display the following behavior:

    - Yellow LED flashes as "clock" signal
    - Green LED will be on to indicate the thread in error in the following order:
        1. Main thread error
        2. Command processing thread error
        3. Mission state machine error
        4. RTC error 
        5. IMU error
        6. Ambient Light error
        7. Pressure error
        8. BMS Error (Critical)
        9. Recovery board error
        10. ECG Leads-off detection error
        11. ECG ADC error
        12. Pi metadata thread error
        13. Audio Error (Critical)
        14. Audio Logging Error
        15. EGC Logging Error
    - Red LED flashes on critical errors

After the error read out either the yellow or red LED will stay on for 10 seconds to indicate if the error is noncritical or critical respectively

# Video Examples
## Tag without Errors
[![Tag without Errors](https://lh3.googleusercontent.com/pw/AP1GczPA2VJNJkREib14K8K6T-964BoZXw3HVtDCa3ZNtmEv63xXoEnKJIjZ3jgdsjZuyL5uXhl26Sz4saoRkErEJz5_nBibAjsPl6jb_Noo5M2kSNryF06TbbJDRoEVTDxODV1xWLUGn_D4ivQrgoQ3jYrs=w516-h917-s-no-gm?authuser=1)](https://photos.app.goo.gl/c528bzNBfoAhrQU76)
## Tag with Critical Errors Annotated
[![Tag with Critical Errors](https://lh3.googleusercontent.com/pw/AP1GczMjPnlPIvuj4ih2k0Ay9tGrK1IjGYE0dLffyGXnCxQpWGUpunwBts7Tif5eHgQM9DXrBDx_7E8dxS-5qGltXKtfGfLdYdhNclo7XzZ8ke0cagkx3chyt2A8BnskcPRkffEjfPZHg2J-eLwh7RUFvmT_=w516-h917-s-no-gm?authuser=1)](https://photos.app.goo.gl/pNazFmZAHJ1PjxYj7)