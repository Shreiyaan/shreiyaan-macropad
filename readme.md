Shreiyaan’s Macropad



This is a three-key macropad with a rotary encoder. I made it for simple media controls and shortcuts that I use regularly. I designed the PCB in KiCad, made the enclosure in Fusion 360, and prepared the firmware using QMK.



The macropad uses a Seeed Studio XIAO RP2040, three MX-style mechanical switches, and an EC11 rotary encoder with a push switch.



The three keys are used for speaker mute, play/pause, and Print Screen. Rotating the encoder changes the volume, and pressing the encoder toggles speaker mute.



I made the enclosure slightly larger so the macropad has a stable base and enough space around the controls to be comfortable on a desk. (and also, so i can design cool things on the case to make it look good)



Schematic:

![Schematic](Images/schematic.jpg)



PCB:

![PCB](Images/pcb.jpg)



Enclosure:

![Full assembly](Images/assembly.jpg)



The folder contains the KiCad schematic and PCB, Gerber and drill files, the STEP enclosure model, BOM, firmware source, compiled UF2 firmware, DRC report and project images.



The PCB DRC has 0 errors and 0 unconnected items. The remaining warnings are mostly related to silkscreen overlapping solder-mask areas.



The firmware has not been tested on assembled hardware yet. I will test the keys and encoder after the PCB is manufactured and assembled.


Use manufacturing_final.zip for PCB manufacturing. It contains the updated Gerber and drill files exported from Macropad_Checked.kicad_pcb. The other Gerber files and manufacturing ZIP are older versions.

Complete 3D Assembly

![Complete 3D assembly](Macropad_Assembled_Case.png)

This shows the complete enclosure, PCB, three switches, and rotary encoder assembled together.

Final 3D assembly file: [Macropad_Assembly_Final.step](Macropad_Assembly_Final.step)


Made by Shreiyaan P Shah.

