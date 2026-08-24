# resetting cisco 3750 password
- make sure putty is installed (putty.exe)
- plug the switch into the pc 
- terminal settings:
   
       -Bits per second (baud): 9600

       -Data bits: 8

       -Parity: None

       -Stop bits: 1

       -Flow Control: Xon/Xoff

- once settings are complete unplug the box
- now plug the cord back in and as you do that hold down the mode button for around 15 seconds until the SYST light stops blinking green, once you let go it should start blinking again
- use the "flash_init" command
- for 3750 switches there is no "load_helper" command
- run the command "dir flash:" to see the directories in flash
- use " rename flash:config.text flash:config.old" and if it is already made use "delete flash:config.old"
- use "boot" to start up the system
- when prompted type "n" the prompt should look similar to this "Continue with configuration dialog? [yes/no]:"
- after type "en" 
- type " rename flash:config.old flash:config.text" to switch the config file back to its old name
- now do "copy flash:config.text system:running-config' which will put the config file into memory
- "configure terminal"
- run "enable secret <new_secret_password>" to change the secret password of the device
- "enable password <new_enable_password>" to change the secret password of the device
- run these commands to reset vty password "line vty 0 15" "password <new_vty_password>" login"
- for console password "line con 0" "password <new_console_password>"
- use "write memory" 