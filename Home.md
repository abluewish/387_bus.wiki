Welcome to the 387_bus wiki!
Dance floor needs at least three bits (LEDs) for each block to control its color (RGB) and the dance floor has 81 blocks. Therefore, 243 bits needs to be transmitted to control a dance floor. In order to transmit commands correctly, we need a communication system built for it. 

In terms of topology, ring can be selected. Token ring is a logical ring topology, but is wired as a physical star from the media access unit. The center block of nine large blocks are nodes on the ring. Then, the rest eight small blocks are wired with the central one. Each small block has a shift resigter.

Protocol: SPI protocol can be used in this dance floor. With SPI protocol, data can be transmitted in serial or parallel form. The maximum speed can be 10 Mpbs. Given that 243 bits needs to be transmitted each time, all of signals can be finished being transmiting in about 25 microseconds. Considering the delay caused by logical gate and shift register, the transmission process can be completed in 100 microseconds.

Cost: Microprocessor -$20-45
LED -$5
shift registers -$5
(optional) microswitches(for interactive) -$40
