###Display Information
Marked:

       FS-1502
     DISPLAY UNIT


###Pinout 
Pin one is oriented in the top right corner of the PCB, closest to the PCB marking shown above.

                              _____
                        GND -|01 02|- GND
                        GND -|03 04|- 74LS259 (Both) Data
                        GND -|05 06|- 74LS259 (Both) A0
    74LS138 E1 (Active low) -|07 08|- 74LS259 (Both) A1
                 74LS138 A2 -|09 10|- 74LS259 (Both) A2
                 74LS138 A1 -|11 12|- SN74LS273N 3D
                 74LS138 A0 -|13 14|- SN74LS273N 1D
    74LS138 E2 (Active low) -|15 16|- SN74LS273N 2D
                         5V -|17 18|- SN74LS273N CLR
                         5V -|19 20|- 5V 
                              ‾‾‾‾‾

###Schematic
With the marking upside down (located in the bottom left corner), the resistors along the bottom are labeled R1 - R15 from left to right. The 74LS259's are labeled A and B from left to right.

###Parts
Display - CSM-57211E  
http://pdf.eepw.com.cn/C20101206/da65ae53c637c18f4120e7f6b7c30e9a.pdf

Flip Flop - SN74LS273N  
http://datasheet.octopart.com/SN74LS273N-Texas-Instruments-datasheet-8442003.pdf

Darlington Transistor Array - ULN2003A  
http://www.ti.com/lit/ds/symlink/uln2003a.pdf

1 of 8 Demultiplexer - 74LS138  
http://ecee.colorado.edu/~mcclurel/sn74ls138rev5.pdf

8-bit Addressable Latch - 74LS259  
http://www.skot9000.com/ttl/datasheets/259.pdf

PNP Darlington - STA402A  
http://www.semicon.sanken-ele.co.jp/sk_content/sta402a_ds_en.pdf