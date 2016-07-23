## Implemented

### DMA Analog Input on Timer Interrupt

DMA transfers analog read data into RingBuffer.

### Innovate MSP Serial Input
19200 8 N 1 Serial Packet Decoding

[LC-2](http://www.innovatemotorsports.com/products/lc2.php) is the first device in the chain.
- Air-Fuel-Ratio

Then an [SSI-4](http://www.innovatemotorsports.com/products/ssi_4.php) that has 4 channels of inputs.
- Injector Pulse width (0 .. 100%)
- O2 lambda volts (0 .. 1.2)
- Air Flow Meter volts (0 .. 5)
- ?

## Possibilities

### GPS Input

[head] Compute velocity and heading by periodically comparing position inputs

[capture] Throttle position switch
- interrupt on edge change?

[capture] Coil pulse for RPM. Or should that be Hall pulse? Is Hall available on Digijet?

[capture] TempII (coolant) and TempI (AFM)
- 10 second timer on secondary/multiplexed ADC?
