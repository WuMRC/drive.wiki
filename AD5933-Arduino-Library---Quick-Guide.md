1. How to install the library <br/>
  1. Copy /drive/AD5933_Lib/AD5933_Custom Folder into .../Arduino/libraries/ (Only AD5933_Custom) <br/>
  2. Click Menu - Sketch - Import Libraries - Add Library... <br/>
  3. Choice the folder ".../AD5933_Custom". <br/>
  4. Done. Just `#include "AD5933.h"` and `#include<Wire.h>` <br/>
2. Quick Instruction <br/>
  1. at the setup() <br/>
    1. Add the initialization code "Wire.begin();" <br/>
    2. Set the setting for external clock. "AD5933.setExtClock(true/false);" <br/>
    3. Reset AD5933. "AD5933.resetAD5933();" <br/>
  2. at the loop() <br/>
    1. You need to follow the procedure described in the datasheet of AD5933 to guarantee the accurate result without any bugs. **(Fig 28, 22/40)**</br>
    2. Please set all variables to ensure the proper operation of AD5933. <br/>
(Start Frequency, Increment, Number to increment, Settling Cycles, Temperature, Sweep Voltage, PGA Gain...) <br/>
```C++
AD5933.setStartFreq(50000);
AD5933.setIncrementinHex(1);
AD5933.setNumofIncrement(2);
AD5933.setSettlingCycles(0x1FF, 4);
AD5933.getTemperature();
AD5933.setVolPGA(0,1);
``` 
<br/>
      c. Obtain the gain factor with "AD5933.getGainFactor(4700);" <br/>
      d. Declare double type array, and Obtain measurement with "AD5933.performFreqSweep(double,double*);" <br/>


A. Acknowledge <br/>
- Reference: https://github.com/open-ephys/autoimpedance/tree/master/code/ardunio
- I referred and inspired by the Github code above.
- I understand and get some of the idea how the flow goes and applied into some functions in my code.