# config
config.ini is a configuration file for the operating system any setting the OS stores is on that file. Messing around in it could make the OS Refuse to boot. Not all setting, There are setting you may want to change.

## NON advanced users
### Auto update
Auto update is a setting to automatically update the OS to the latest version. But unlike windows, we allow you to turn this off. Turning this off will mean to update you will have to run `>update` to update the OS.

`AutoUpdate = on` this can be changed to `on` or `off`

### Debug mode
Debug mode will show you each part of a command so if the OS is not booting or a command is not working we can help you find the problem 

`DebugMode = Off` you can change debug mode to `on` or `off`

### HasPython
This is a pop up that will come up asking if you have python befor you run it. We have not implemented an auto turn of for this pop up yet so to turn it off you have to manualy do it

`HasPython = no` this can be `yes` or `no`