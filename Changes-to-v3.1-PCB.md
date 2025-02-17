# Changes
After testing here is the list of required changes:
* desolder 24V input and output ESD diodes - they start conducting at 18V (out of spec), and get really hot quickly at these voltages, if your input/output voltage will not exceed 12V they should be fine

Recommended changes:
* replace one of the voltage regulator resistors to 1K (can be 0603 or 0805 size)
  * this will raise the Vmcu to 5V from 3.7V and thus will increase the voltage at which the MOSFET is driven (leading to increased efficiency), but also make the LEDs brighter
  * the cost of this operation is the increase of the quiescent current of the voltage regulator from 25uA to around 0.7mA

![vectatus-pcb](https://github.com/user-attachments/assets/0548f8eb-bc15-4c3c-9a7a-9bbf7881a6eb)
