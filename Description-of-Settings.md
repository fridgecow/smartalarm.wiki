# Smart Alarm
All settings related to the alarm functionality are in here
## Smart Alarm Enable / Disable
Toggles whether the alarm will go off at the specified time
## Alarm Latest
The alarm will go off before this time
## Alarm Window
The alarm will go off up to this many minutes before "Alarm Latest"
## Snooze
This is how many minutes the snooze button will dismiss the alarm for

# Export & IFTTT
All settings related to connecting Smart Alarm with other applications are in here
## Export Email
The email address exports go to. You will be sent a confirmation email when you fill in this field
## Auto Export
Toggles whether exports are done whenever the tracker is stopped
## IFTTT maker key
The key with which webhooks will be sent. [More details here](ifttt)
## Server URL [version 1.8.1]
This lets you set which server exports are sent to. This is `https://smartalarm.fridgecow.com` by default. To set up your own server, see [smartalarm-server](https://github.com/fridgecow/smartalarm-server). Since the keyboard on Wear OS does not have a ":" character, ";" are treated as ":" in the URL. You could also [edit the URL via ADB](https://stackoverflow.com/questions/1243079/how-to-examine-sharedpreferences-from-adb-shell)

# Tracking
All settings related to actual tracking functionality and configuration are here.
## Auto Start
Contains settings that allow tracking to start at a specific time daily. This can mimic automatic sleep tracking, but without the constant battery draw.
### Auto Start?
Toggles auto start
### Start Time
The time when tracking will automatically start if auto start is enabled.
## Accelerometer Polling Rate
The rate at which the sensor is polled - slower values should improve battery performance, but reduce accuracy.
## Datapoint Frequency
The rate at which datapoints are collected. Higher values will significantly improve battery performance, but ability to track sleep cycles and REM will be greatly reduced.
## Heart Rate Monitor
All settings related to HRM are here
### Record Heart Rate
Whether or not to record Heart Rate. Disabling this significantly improves battery, but there will no longer be REM detection.
### Smart Monitoring
Whether to intelligently enable/disable the HRM at critical times, or keep it enabled the whole time. Smart Monitoring enabled improves battery performance.
### HRM Polling Rate
Same as accelerometer polling rate.