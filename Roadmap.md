# Current firmware version
Current firmware version is **v.1.0**.

_If you own a Vectatus board and want an update send me an email and I will provide a binary for you._

# Working

* modes:
  * Idle mode
  * CV (Constant Voltage)
  * CC (Constant Current)
  * Charger - dedicated charger mode that can consist of CC/CV based on the specific needs of the target battery
    * tested with:
      * 1.5V alkaline
      * 3.7V LiPo cell
  * Calibration mode - allows users to fine tune input and output voltages and currents via onboard buttons (NO PC NEEDED to calibrate)

* reverse polarity protection on input
* short-circuit protection on output
* overcurrent protection on output and input
* soft start
* overvoltage protection on output when load is disconnected

# Work in progress

* MPPT mode - partially done as user can manually adjust MPPT voltage via buttons, later will have a Perturb and Observe (P&O) algorithm 

# Planned

* overdischarge protection - need to figure out user friendly way of disabling it, in case Vectatus is powered from variable/unstable power source
* LED voltmeter / charge % meter - displays % of battery when battery used as input and displays % charged when charging the battery using the onboard set of LEDs

# Will not be implemented

* USB Power Delivery (USB PD) standard
  * due to complexity this will not be supported