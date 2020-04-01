# Installation

## Summary
Here we will go into as much detail as possible about how to install the Security Control System.

I use this keypad with the Security Controller, this one by SioxerNikkita
Url: https://steamcommunity.com/sharedfiles/filedetails/?id=850671150

These instructions are for installation with the keypad and keypad LCD above.  Other blocks should be able to use this script if they follow similar steps.

## Installation Steps
1) Add a door.  
2) Add a keypad near the door  
3) Add a keypad LCD to the keypad  
4) Program the keypad buttons: (See a note in "Important Considerations" below)

    a) Number buttons should be programmed like with run args like this  

        1 KeypadName 

    b) `KeypadName` should be the name of the keypad you are modifying as it appears in the terminal.  It is Case Sensitive! You do not need to include the tag that gets added below, but the name should be **UNIQUE!  DEFAULT NAMES ARE NOT GOOD ENOUGH!**  

    c) The button should trigger a run on the security controller PB and pass the args of the button pressed, a single space, and the name of the keypad  

5) Add the custom data to the keypad  

    a) custom data should follow the following format:  

        door_name=doorName  
        lcd_name=KeypadLCDName  
        passcode=1234:SUCCESS!  
        passcode=4321:Go In!  

    b) The `door_name` is assigned the name of the door entrered in the terminal, it is currently recommended not to use spaces and not to have 2 doors with the same name 
 
    c) The `lcd_name` is  assigned the name of the lcd entrered in the terminal.  The   
same recommendations apply for formatting  

    d) `door_name` and `lcd_name` values are Case Sensitive!  They should match exactly what is in the terminal!

    e) Any number of `passcodes` can be specified with matching messages.  If codes are the  
same, the first one found will be used for the message.  

6) add the following string to the keypad name "[keypad]"  The control program will pick up  
and register the new pad.

## Exit switches
If you add a button or a wall switch to open the door on the secure side, you can set the action to run the script with the arguments "CMD_OVERRIDE nameOfKeypad"  and it will open the door without entering a code.


## Important Considerations
- Make sure that the Programmable block running the Security Controller System, All Keypads being controlled by it, all keypad LCDs updated by it, and the doors controlled by it, are all owned by the same player.  This is particularly important when you are building a scenario!

- The way the buttons show up in the action editor for the keypad mentioned above are as follows:


        Page 1 - Buttons 1 through Buttons 9 map to numbers 1 through 9 on the keypad    
        Page 2 - Button 1 is 0; Button 2 is Clear "C"; Button 3 is Ok`    