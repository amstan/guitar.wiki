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
* 3.3V -> MCU+logic
* GND
* SDA - I2C
* SCL - I2C

Due to the need of modularity and ease of installation i want to stay away from wires. Ideally contacts should be used. Perhaps a long rail(capable of carrying about 4A for the lights) underneath the boards, and contacts dropping from each of them to it.

### Enumeration
Since all frets are on a bus, and nothing intrinsic about the wiring tells the mcus what position they're at, there's going to be a need for a routine where frets are activated in order and they'll save their position.

## Partslist
* Small board, should be cheap because of volume
* 6x[ws2812 LEDs](http://www.alibaba.com/product-gs/654076392/5050_SMD_LED_WS2811_built_in.html)
* 1x[MSP430G2452](http://www.digikey.ca/product-detail/en/MSP430G2452IRSA16R/296-28129-1-ND/2514242)
* 1x[Connector](http://www.digikey.ca/product-detail/en/70AAJ-5-M0G/70AAJ-5-M0GTR-ND/2537924)
