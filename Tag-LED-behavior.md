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

After the error read out the either the yellow or red LED will stay on for 10 seconds to indicate if the error is noncritical or critical respectively