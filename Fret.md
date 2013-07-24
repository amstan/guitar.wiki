## Features
* 6x capacitive touch areas (top area)
* 6x RGB leds (mounted at the top as well, also acts as tactile feedback)
* Uses
    * fret area(about 20 of them)
    * Headstock(perhaps for choosing the tuning),
    * Electronics area on the bottom(settings again)
    * Strumming area, though perhaps this needs a separate board with bigger sensor areas.

## Interconnects
Each fret board will be self contained and will communicate via a bus to the main board.

### Pinout:
* 5V -> LED
* Noisy LED GND
* 3.3V -> MCU+logic
* GND
* SDA - I2C
* SCL - I2C

### Methods:
Perhaps a long rail(capable of carrying about 4A for the lights) underneath the boards, and [contacts](http://www.digikey.ca/product-detail/en/70AAJ-5-M0G/70AAJ-5-M0GTR-ND/2537924) dropping from each of them to it. $1/fret. Might not make contact

Long(all the way in the neck) 22AWG(7A) wires with single idc connectors: 6x [SMD Connectors](http://www.digikey.ca/product-detail/en/709176001422006/478-6141-1-ND/2344261). $1.6/fret

SMD header pins + Ribbon Cable(multiple wires for more current) + IDC Connectors. More than $2/fret. Probably big.

### Enumeration
Since all frets are on a bus, and nothing intrinsic about the wiring tells the mcus what position they're at, there's going to be a need for a routine where frets are activated in order and they'll save their position.

## Partslist
* Small board, should be cheap because of volume
* 6x[ws2812 LEDs](http://www.alibaba.com/product-gs/654076392/5050_SMD_LED_WS2811_built_in.html)
* 1x[MSP430G2452](http://www.digikey.ca/product-detail/en/MSP430G2452IRSA16R/296-28129-1-ND/2514242)


##Hardware
###Wood
* Buy a piece of hardwood
* Cut slot with a table saw/router(space for wires/components)
* Make holes for screws, mount pcbs
* Round the bottom

###Mounting
* machine screws:[4-40thread 3/16"long 100qty	96640A052	$6.79](http://www.mcmaster.com/#machine-screw-fasteners/=nr5k1a)
* tnuts:[100qty	90975A002	$10.29](http://www.mcmaster.com/#tee-nut-inserts/=nr5t0n)
* [Tap](http://www.leevalley.com/en/hardware/page.aspx?c=&p=40057&cat=3,41306,41330&ap=1)