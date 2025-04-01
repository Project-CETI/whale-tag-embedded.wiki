# CETI - Whale Tag - Field Deployment Checklist
## CETI Whale Tag v2.3
November 21st 2024

Edited: Jan 6th 2025

Edited: April 1st 2025

### Night before
* Ensure Previous data has been offloaded (see description in “On Retrieval” section) 
* Check that the tag is behaving properly
    * Ensure `cetiTagApp` is running: 
        ```
        sudo systemctl start ceti-tag-data-capture
        ```
    * Pause the mission state Machine: 
        ```
        sudo sendCommand.sh "mission pause"
        ```
    * run `cetiHWTest` for surface level view of working systems on tag using command. This also generates normal tag data.
        ```
        sudo cetiHWTest
        ```
    * Offload tag data (every file in `/data/`)
    * look at data using MATLAB scripts to check behavior.
    * Upload test result files to `experimental/projects/Harvard-Whale-Tags/experimental/projects/Harvard/wt-xxxxxxxx/yyyy-mm-dd/` on AWS.
* Configure settings for the next day (`/data/config/ceti-config.txt`)
    * If `/data/config/ceti-config.txt` does not exist, copy the nonvolatile version: 
        ```
        sudo cp -v /opt/ceti-tag-data-capture/config/ceti-config.txt /data/config/ceti-config.txt
        ```
    * edit `/data/config/ceti-config.txt` using your favorite text editor: 
        ```
        sudo nano /data/config/ceti-config.txt
        ```
* Charge Tag
    * Attach 10 pin connector and power on. If in sleep mode the Tag will turn on only drawing ~200 mA, after ~30 seconds the tag will automatically enter wake mode (and current draw should increase
    * Once in wake mode. Reapply magnet, and let charge for until current draw is ~0 mA 
* Test fishtracker (or argo tracker)
    * Test VHF beacon you plan on using with handheld
    * Record frequency
    * Wrap in e-tape to ensure tight fit in tag 
    * Insert fish tracker all the way into tag
* Argos (if using)
    * Record ID
    * Use TagAgent to:
    * Check that Argos tag is charged
    * Run `Advanced > Argos Transmitter Test` to check that argos messages are being successfully sent to the Argos satellites.
    * Put the tag into `Auto-Start` mode.
    * Mounting Argos and/or Fish Tracker
    * Loosen both M3 bolts so the argos can easily slide in and out
    * Wrap one layer of tape around argos where the plastic part will clamp once fully inserted
    * Insert argos according to video tutorial 
* Tighten Both M3 bolts for Fishtracker and/or argos alternating between them so it clamps evenly, tighten to the point you cant pull them out with reasonable force
* Check return information (Whale Research Equipment, $$$ if found, phone #, email, etc) on bottom of the tag
    * Print return info
    * Seal on tag with clear nail polish or thin layer of 5-minute clear epoxy
* Set Burnwire
    * Put dielectric grease on the banana plug of the burnwire. Do not get on the wire part of the burnwire.
    * Fold clear tubing to crimp and wrap wire around the screw then tighten to secure
    * Using a smooth flat surface press the suction cups down and leave overnight to ensure good suction. If possible record a timelapse to see how long it takes for the suction cups to detach if at all.
* Replace any reflective tape stickers that may be missing
### Day of
* Before leaving Mango House:
    * Release suction cups from overnight suction test
    * Remove from charging
    * Apply dielectric grease to the charging pins on the tag, and push the silicone cap back down over the pins (or make a new cap out of dental putty).
    * ECG - suction cups
        * Use tool to apply paste to electrode in each cup
        * Cover each cup

### On the boat:
* Layout all tags ensuring:
* All the suction cups are usable and attached
* Dielectric grease has been added to the suction cup tag interface and the 10 pin connector pins.
* Argos module and antenna are attached and turned on

### For quick changes to configurations in field:
* Check time of release for burn wire
* SSH into Tag
* Stop Service:  
    ``` 
    sudo systemctl stop ceti-tag-data-capture.service
    ```
    * if service doesn't stop, press `ctrl + c`, and kill `tagMonitor.sh`
       ```
       sudo pkill -9 tagMonitor.sh
       ``` 
* Edit Config File:  
    ```
    sudo nano /data/config/ceti-config.txt
    ```
* Start service: 
    ```
    sudo systemctl start ceti-tag-data-capture.service
    ```
### Time of Deployment
#### Drone Deployment
* Remove magnet
* Start up sequence finishes correctly. See: [Tag-LED-behavior](Tag-LED-behavior)
* Receive APRS message on handheld if APRS enabled
* 3 rotation by hand of the tag for imu
* Check that you get the beeps with the yagi, write down frequency
* Insert tag into deployment claw (Warning: there are two version of the claw as the front of the tag got slightly thicker in V2.2-6 and above) 
* Leave drone and tag on flat surface
* Attach drone battery and leave on surface for ~10 seconds to calibrate
* Remove ECG caps
* Deploy
* If need to change the time go to Day of Section
* On missed Deployment
    * ECG cup foam will hold water that will affect adhesion. On missed attempts I suggest swapping out the ECG cups for dry ones. However compressing wet cups into a paper towel will remove a majority of trapped water.

### On Retrieval
* Take pictures of the tag from various angles to record damage, document if it’s burnwire triggered, etc.
* Rinse in freshwater as soon as possible
* Reapply magnets to tag and fishtracker using electrical tape.
* Attach to charger to reboot (be sure to be on CETI network)
* (optional) connect tag to ethernet for faster offload speeds
* Offload Data
* Option A:
    * Offload data using scp 
        ``` bash
        scp pi@wt-xxxxxxxx:/data/*.* /path/to/destination # where xxxxxxxxx is the serial number of the tag
        ```
    * Upload data to aws using web interface
    * Clear tag:
        * SSH into tag
            ```
            ssh pi@wt-xxxxxxxx
            ```
            * Stop Service:  
                ```
                sudo systemctl stop ceti-tag-data-capture.service
                ```
            * Clean Directory:  
                ```
                sudo rm /data/*.*
                ```
* Option B:
    * Offload data using `ceti whale-tag -t wt-xxxxxxxx` where xxxxxxxxx is the serial number of the tag
    * Upload data to aws using ceti s3upload ./data 
    * Clear tag ceti whale-tag -ct wt-xxxxxxxx

### To Store
* Charge the tag (see description is “Night before” section).
* Attach the charging connector
* SSH into tag
    * Stop the tag data capture service
        ```
        sudo systemctl stop ceti-tag-data-capture
        ```
     * Put tag to sleep
        ```
        sudo tagSleep.sh
        ```
    * Shutdown system
        ```
        sudo shutdown now
        ```
* Remove charging connector (tag should now be off (no lights))
* Apply magnet to the tag’s fishtracker to maintain battery life

### To Wake up
* Power the tag externally, the tag should wake up automatically after 30 seconds. 
* (if needed: `sudo tagWake.sh`)
