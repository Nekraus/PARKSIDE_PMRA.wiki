Welcome to the PARKSIDE_PMRA wiki!

# Factory mode
(WIP)
By using the uart port next to the battery slot, factory mode can be activated.  
Put tx uart to gnd activate it.


# Battery Communication
thanks to @christian-nils for measuring some traces.  
Go check his repo here https://github.com/christian-nils/PMRA_B2/tree/main/battery.  

The Battery is connected by two wires to the mainboard : CS and DS.  
CS is used in charge mode to send two u16 values: the status of the battery and the capacity of it.  
DS is used in discharge mode as heartbeat and to read the temperature.  

The use of the factory mode give the status and capacity but also the battery type (new or old).  
Maybe the unbalanced battery are the old one. I tested with the 2Ah and the connected 4Ah, the result was new type.  
`battery type NEW regist 0.000battery staus 0x4477 capacity 0x8833`   
msg for 2ah battery

| Battery Status |    meaning    |
| -------------- | ------------- |
| 0x4477 | good |
| 0x22cf | ? |
| 0x11c3 | low voltage |
| 0x09f0 | ? |
| 0x063c | error? very low voltage |
| 0x6c55 | ? |
| 0x6c00 | ? |
| 0xfffe | timeout |  


I fix a broken 8ah battery by charging via the 200ohm charger, first status was 0x063c then 0x11c" (with low battery msg on the lidl app) and finally 0x4477 status above 13,5V.
timeout status is done in the firmware if no status can be read under 2,7s.


## Getting Battery Type
The original firmware find first the type of the battery by reading the DS pins.  
The communication is activated by setting PB6 ON that put 5V on DS Line and PB7 OFF that let CS line floating.  
(WIP) Pulse -> new battery, voltage range old or new battery  

## Getting Battery Status

The communication is activated by setting PB7 ON that put 5V on CS Line and PB6 OFF that let DS line floating.
A timestamp is set when CS line is on for timeout detection.  
Timer 2 is used and set to 1Mhz with interrupt on autoreloader.  
Interruption is set on falling edge on PB8, on first falling edge timer2 autoreload is set 49999. Means 50ms.
The timer is reset every time a falling edge is detected, this a way to be sure to get the begin of a msg.
When 50 ms elapsed, the first falling edge is the first bit and timer is set to 1040 (1,04ms).
After the bits are set either by falling edge or timer elapsed until 39 bits are read.

