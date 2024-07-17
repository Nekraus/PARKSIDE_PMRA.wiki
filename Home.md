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
| 0x11c3 | ? |
| 0x09f0 | ? |
| 0x063c | error? |
| 0x6c55 | ? |
| 0x6c00 | ? |
| 0xfffe | timeout |  

timeout status is done in the firmware if no status can be read under 2,7s.


## Getting Battery Type
The original firmware find first the type of the battery by reading the DS pins.  
The communication is activated by setting PB6 ON that put 5V on DS Line and PB7 OFF that let CS line floating.  
(WIP) Pulse -> new battery, voltage range old or new battery  

## Getting Battery Status

The communication is activated by setting PB7 ON that put 5V on CS Line and PB6 OFF that let DS line floating.  
The battery send a pulse train of 32 bits : 16bits for status and 16 bits for capacity.  


