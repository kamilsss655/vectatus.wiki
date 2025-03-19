# Idle currents

* Voltage regulator quiescent current: 0.7mA
* Vectatus idle current (converter off, LEDs on): ~14mA

# Operating voltage

* Input minimum voltage: ~2V (indicator LED are very dim at low voltages, but the device works as intended)
* Maximum input voltage: 20V (nothing got hot)

# Efficiency tests

Here are couple of efficiency tests. It appears that the higher the load, the higher the efficiency. Also changing the switching frequency appears to increase the efficiency. Currently Vectatus will auto-switch the switching frequency to get best efficiency.

## 12V Power supply -> Power LED (run at 0.29A constant current)
| IN    | OUT   |
|-------|-------|
| 12.02V| 8.40V |
| 0.26A | 0.29A |
| 3.13W | 2.44W |

**Efficiency: 78%**

## 12V Power supply -> Power LED (run at 0.46A constant current)
| IN    | OUT   |
|-------|-------|
| 11.95V| 8.60V |
| 0.42A | 0.46A |
| 5.02W | 3.96W |

**Efficiency: 79%**

## 12V Power supply -> Power LED (run at 0.89A constant current)
| IN    | OUT   |
|-------|-------|
| 11.95V| 9.05V |
| 0.84A | 0.89A |
| 10.04W| 8.05W |

**Efficiency: 80%**

## 5V power supply -> 12V light bulb
| IN    | OUT   |
|-------|-------|
| 4.87V | 11.8V |
| 453mA | 145mA |
| 2.2W  | 1.71W |

**Efficiency: 77%**

# Protections

## Input over-current protection
Works.
## Output over-current protection
Works.

## Input reverse voltage protection
Works.
Device is protected from reverse voltage via input fuse. This fuse also protects against MOSFET failing short.
Depending on fuse type used it might protect power source (battery, DC converter etc) from excessive current. Single use, non-resettable fuse is recommended if the power source needs to be protected. If device is to be used experimentally and under supervision a resettable fuse can be used, but it will not completely prevent current flow in reverse voltage scenario (I measured 0.7A with a resettable fuse).

## Output reverse voltage protection
Battery connected to output with reverse polarity triggered MCU to detect overcurrent condition and enter error mode.
It appears that that this condition could have damaged the output current sensing, as it now appears to be zero.
Possibly caused by overvoltage to one of the ADC input pins.

Yup, seems that pull-up protection diodes inside MCU failed short after such condition. The device still works but measured output current remains 0. Device detects it as a fault and enters error mode, disabling the output as expected.

Needs investigation whether some simple countermeasure can be done. Commercial solutions (such as https://www.analog.com/en/resources/app-notes/an-171.html) are not really suitable here as they require a pass element to the output which would require another power MOSFET on the board and would reduce efficiency.

**UPDATE: It appears that the output current sensing survived reverse output battery connected. After re-calibration the device senses the output current correctly across the whole operation range. Perhaps this fault caused some internal, permanent changes to the circuit/MCU or the surge current within the MCU caused EEPROM wipe/malformation, or some other condition happened which I am unaware of. Considering above though it is unadvised to reverse connect the battery to the output terminals.**