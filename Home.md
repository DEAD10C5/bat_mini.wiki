Welcome to the bat_mini wiki!


## Battery

* The board uses a CR2032 coin cell battery. 
* Insert the battery with the smooth positive (+) side up. 
* Insert the battery about 90% of the way. Pushing all the way in will not make proper contact.  

## Programmer 

- By default Arduino IDE doesn't support ATtiny84 so we should add ATtiny boards to Arduino IDE. 

Open File -> Preferences and in the Additional Boards Manager URLs give this url [https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json](https://raw.githubusercontent.com/damellis/attiny/ide-1.6.x-boards-manager/package_damellis_attiny_index.json).

- After this is done open Tools -> Board -> Board Manager
- After opening Board Manager scroll down the list where it says "attiny by Davis A. Mellis". Click on that and install it.
- After installing now you would be able to see a new ATtiny entry in the Board menu

