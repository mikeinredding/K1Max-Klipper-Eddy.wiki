## Eddy Install
Copies files from script directory/files/eddy/klippy to /usr/share/klipper/klippy
creates directory /usr/data/printer_data/config/Eddy-Helper
creates sub directory eddy
copies eddy.cfg and fan_control.cfg into /usr/data/printer_data/config/Eddy-Helper/eddy
adds force move section to printer.cfg
comments adds includes for relevant configs to printer.cfg
comments out conflicting sections of printer.cfg
edits eddy.cfg and populates address of eddy
in sensorless.cfg adds new G28 macro that moves to bed center
in gcode_macro.cfg creats macro FAKE_HOME that makes the printer think it is homed a X=150,Y=150,Z=100 so you can use mainsail to move the bed to bed center for calibration
overwrites probe.py with newer version needed for screws tilt adjust to function properly later may look into if I can just import the required modules but that's tomorrows problem

## Modify Screws Tilt
Copies appropriate screws-tilt-adjust cfg file to the config/Helper-Script folder overwriting the symbolic link for the one for the helper-script

## Cleanup
Copies cleanup.cfg to /config/Eddy-Helper/cleanup/ and addes include to printer.cfg
cleanup.cfg contains delayed gcode that runs a shell command that will delete time lapse videos and print gcode files older than 30 days 2 minutes after the machine boots. Deleted files are logged to /var/log/creality_cleanup.log


