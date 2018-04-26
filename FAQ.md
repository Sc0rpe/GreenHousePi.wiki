### How do i have to set up my config?
* Set up your config as a text file in /etc/Hydro/hydro.cfg . You can specifiy one variable in each row. For setting the maximum humidity to 60% you would write:
`HUMIDITY=60` 
You can look up all available variables in the Documentation->General->GreenPi_Config_Documentation

### Where to set up the Pin Mapping?
* You can specifiy your Pin Mapping in a text file. The path to this text file can be set in the config with
`PIN_MAPPING_PATH=/your/path/yourfile.txt`
The default path is `/etc/Hydro/pins.txt` Please specifiy one Pin mapping per row like `FAN_PIN=21` for the pin to toggle the fan. You can look up all available pin mapping names in the Documentation->General->GreenPi_PinMapping_Documentation

