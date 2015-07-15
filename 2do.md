* Implement sleep & periodic check for darkness (ldr with voltage divider on A5) , if dark wake up. (Herman) (testmode where a MonkeyLives will keep it awake despite light level)
* Make loop() non-blocking aka. proper delays ledtime and rest. (should be possible ledtime is shorter than rest and vice versa) (Olav & Herman)
* Random 2 byte id in packet with local 'memory' for previously received packets (if re-receive: ignore)
* Code for basic functions for A1, A2, A3.
* Interaction modes. 
* Build OlavPIXI (the control station)
* RGB colors for dummies. (Olav)


Done:
* Fadein, fadeout etc. in the PIXI (Herman & Olav)
* Ledtime (time the led is turned on) is missing in packet. (Herman)
* Fadeout across the field. (protocol) (Olav)
* Implement battery status through special packet & leds (red, orange & green with delay). (Olav)
* Charging station
* Programming solution, (no pogo pins :()
* Solar, does it charge? -> it should