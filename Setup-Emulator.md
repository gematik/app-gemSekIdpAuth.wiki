We want to extend the ReadMe in the emulator directory to give a bit more context.  
`createEmulator.sh` as the name suggests creates the actual emulator thus executes the required `adb` commands this requires JAVA8 to work. Before first boot `config.ini` is copied into the directory of gsia_emulator, feel free to change the configuration to your liking.  
As the first boot is completed the `configureEmulator.sh` starts installing gsia.  

> Important to mention: Your bash needs to be inside of the gsia project so the executed gradle tasks can be performed!  

Afterwards `configureEmulator.sh` installs the given DiGA according to the path provided if `INSTALL_CUSTOM_DIGA=1` otherwise this step will be skipped.  
Now you have an emulator on which gsia and DiGA is installed.  

Whenever `createEmulator.sh` is executed the previous emulator named "gsia_emulator" is overwritten by a new instance.