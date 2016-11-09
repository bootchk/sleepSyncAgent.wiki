## Intro

This describes limits of the algorithm due to:

* the algorithm itself
* limits of current hardware

The goals are:

* reduced power consumption
* least probability of losing sync
* shortest time to achieve sync after startup from power off
* shortest latency to receive work messages

The context is:

* power is harvested and often exhausted
* no other communication to an external clock
* no unit with external power
* units have local clocks using 32kHz crystal with about 20ppm accuracy
* the radios take much more power (3mA) than the local clocks (<2uA)

(Typically, you see "two years on a coin cell" quoted for the radio.  That is for a beacon, where the radio is duty cycled but is talking to a unit that is always powered and listening or repetitively broadcasting, such as a phone.)

## Duty Cycling

Duty cycling means: turning on and off.  Duty cycling reduces average power.

The radio is duty-cycled.  When the system is sleeping, the radio is off. The local clock is kept on, except when power is exhausted, the local clock stops and sync is lost.

For typical currents (3mA for the radio, 1.5uA for the local clock), for a duty cycle of 2,000, the radio uses as much charge (energy) as the local clock.  The radio dominates the power budget at duty cycles below 2,000.  Thus it is also important to keep packets short to minimize radio current.

A too-large duty cycle would not keep sync.

A large duty cycle increases the latency of work messages.

     
