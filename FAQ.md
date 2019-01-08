# My roms are not listed
Some pre-configured emulators use a filter to only show roms with a certain extension (e.g. ".zip"). If your roms are not in that format, they are not show. You can either edit the configuration file by hand and add the extension yourself, or you can disable the filtering altogether. 

To add the extension, access the folders on the device using USB and a PC, and edit the configuration config.json (e.g. config/main/004 GAMEBOY/config.json)

Change the ` "fileFilter": [
        ".zip"
    ]`

to something like ` "fileFilter": [
        ".zip", ".gb"
    ]`