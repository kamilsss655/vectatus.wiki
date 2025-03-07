# Idle currents
* Voltage regulator quiescent current: 1mA
* Vectatus idle current (converter off, LEDs on): ~14mA
# Efficiency tests
Here are couple of efficiency tests. It appears that the higher the load, the higher the efficiency. Also lowering the switching frequency appears to increase the efficiency, at the cost of higher output voltage ripple. Currently Vectatus will auto-switch to lower switching frequency if the power output has reached its limits to get more output power. So far it works quite well.

## 30W solar cell -> LED panel
| IN    | OUT   |
|-------|-------|
| 3.8V  | 2.63V |
| 193mA | 127mA |
| 0.73W | 0.33W |

Efficiency: 45%

## 5V power supply -> 12V light bulb
| IN    | OUT   |
|-------|-------|
| 4.87V | 11.8V |
| 453mA | 145mA |
| 2.2W  | 1.71W |

Efficiency: 77%