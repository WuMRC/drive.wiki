TODO: Il Taek, please write the instructions for use. (ACK by itkwon)

1. How to install the library <br/>

  a. Copy /drive/AD5933_Lib/AD5933_Custom Folder into .../Arduino/libraries/ (Only AD5933_Custom) <br/>
  b. Click Menu - Sketch - Import Libraries - Add Library... <br/>
  c. Choice the folder ".../AD5933_Custom". <br/>
  d. Done. Just `#include "AD5933.h"` <br/>

2. Quick Instruction

3. Library Function Instruction

<br/>
##### **Note: Unless noted otherwise, the bool type function returns true if the operation succeed, returns false if failed.** <br/>
##### **Note: Currently, Logging Feature is disabled, and DO NOT USE THIS. (due to the recent bugs)** <br/>
##### **Note: Currently, Debugging is in progress to make some minor changes.** <br/>
<br/>

  a. **getTemperature()** <br/>
This function just returns temperature measurement. It should be done before a frequency sweep. The return type is double.

Declaration
```C++
double AD5933_Class::getTemperature()
```

Usage Example
```C++
AD5933.getTemperature();
varTemp = AD5933.getTemperature();
```
<br/>
  b. **getMagOnce()** <br/>
The function to get the magnitude of impedance once. This function does not control the chip, so users should control the chip manually to use this function. (See Datasheet to learn how to control the chip by writing control register and using setCtrMode function.) Using other functions is recommended to perform frequency sweep or to get Gain Factor(getGainFactor).

Declaration
```C++
double AD5933_Class::getMagOnce()
```

Usage Example
```C++
AD5933.getMagOnce();
varTemp = AD5933.getMagOnce();
```
<br/>
  c. **setStartFreq(long)** <br/>
This function can set the start frequency of frequency sweep. The scale of the frequency is Hz. Internally, the frequency is converted into hexadecimal number with different scale. Thus, actual start frequency is different from the frequency specified. This function should be recalled if the internal/external clock rate is changed.

Declaration
```C++
bool AD5933_Class::setStartFreq(long startFreq)
```

**long startFreq** - This input takes start frequency for frequency sweep in long integer type.

Usage Example
```C++
AD5933.setStartFreq(50000);
varTemp = AD5933.setStartFreq(10000000);
```
<br/>
  d. **setIncrement()** <br/>
Function to set the value of increment frequency. Internally, the frequency is converted into hexadecimal number with different scale. Thus, actual increment frequency is different from the frequency specified. This function should be recalled if the internal/external clock rate is changed.

Declaration
```C++
bool AD5933_Class::setIncrement(long increment)
```

**long increment** - This input takes increment frequency for frequency sweep in long integer type. The scale is Hz.

Usage Example
```C++
AD5933.setIncrement(500);
varFlag = AD5933.setIncrement(10000);
```
<br/>
  e. **setIncrementinHex()** <br/>
Function to set the hexadecimal value of increment frequency. One in hexadecimal magnitude corresponds unique amount of frequency calculated with the clock frequency of AD5933. This function should be recalled if the internal/external clock rate is changed.

Declaration
```C++
bool AD5933_Class::setIncrementinHex(long freqHex)
```

**long freqHex** - This input takes increment frequency in uniquely scaled hexadecimal value for frequency sweep in long integer type. One in 'freqHex' is not 1Hz.

Usage Example
```C++
AD5933.setIncrementinHex(0x1a);
varFlag = AD5933.setIncrementinHex(1);
```
<br/>
  f. **setNumofIncrement()** <br/>
The function to set number of incrementing sweeping frequency. In other words, this function can set how many times the chip increment the frequency during the frequency sweep.

Declaration
```C++
bool AD5933_Class::setNumofIncrement(int num)
```

**int num** - This input takes the number of increment.

Usage Example
```C++
AD5933.setNumofIncrement(10);
varFlag = AD5933.setNumofIncrement(2);
```
<br/>
  g. **setSettlingCycles(int, byte)** <br/>
Function to set settling cycles. User also choose the multiplier of settling cycles. Number of settling cycles multiplied by the multiplier determines the delay before the ADC(Analog-Digital Converter) operates. 

Declaration
```C++
bool AD5933_Class::setSettlingCycles(int cycles, byte mult)
```
**int cycles** - Takes number of cycles to settle. <br/>
**byte mult** - Takes the value of multiplier. <br/>

Usage Example
```C++
AD5933.setSettlingCycles(100,1);
boolean varBool = AD5933.setSettlingCycles(200,4);
```
<br/>
  h. **resetAD5933()** <br/>
Function to reset AD5933 chip.

Declaration
```C++
bool AD5933_Class::resetAD5933()
```

Usage Example
```C++
AD5933.resetAD5933();
boolean varBool = AD5933.resetAD5933();
```
<br/>
  i. **setExtClock(bool)** <br/>
The function to enable/disable external clock.<br/>
**Note:** It is recommended to execute this function in setup() to clearify. 

Declaration
```C++
bool AD5933_Class::setExtClock(bool swt)
```
**bool swt** - Boolean type variable to set enable/disable external or internal clock of AD5933. <br/>

|Value|Description|
|-----|---------------------------|
|**true**| Set to use external clock. |
|**false**| Set yo use internal clock. (16.776Mhz)|

Usage Example
```C++
AD5933.setExtClock(true);
boolean varBool = setExtClock(false);
```
<br/>
  j. **setVolPGA(byte, byte)** <br/>
Function to set sweeping voltage and PGA Gain.

Declaration
```C++
bool AD5933_Class::setVolPGA(byte voltageNum, byte pgaGain)
```
**byte voltageNum** - Takes numbers uniquely assigned to each voltage.

|Value|Voltage Amplitude|
|-----|---------------------------|
|**1**| 2.0 Vpp |
|**2**| 200 mVpp |
|**3**| 400 mVpp |
|**4**| 1.0 mVpp |
<br/> **Note1:** They are typical values with 3.3V power supply. See Figure 4-10 in datasheet. 
<br/> **Note2:** Vpp means 'Volt Peak to Peak'.
<br/> **Note3:** It print out error and return false if other number is on the input.
<br/>

**byte pgaGain** - Takes PGA Gain multiplier. <br/>

|Value|Multiplier|
|-----|---------------------------|
|**1**| x1 |
|**5**| x5 |

<br/> **Note3:** It print out error and return false if other number is on the input.

Usage Example
```C++
AD5933.setVolPGA(1,5);
boolean varBool = setVolPGA(4,1);
```
<br/>
  k. **setCtrMode()** <br/>
It has two forms of input. 
Programmers can use first form mostly, but you can use second form if you want to reduce communication workload and have up-to-date register value of control register. <br/>
**Caution!** Improper sequence of modifying control mode result in malfunction or bug. Please read the datasheet carefully! (Fig 28, Page 22/40)

Declaration
```C++
bool AD5933_Class::setCtrMode(byte modetoSet)
bool AD5933_Class::setCtrMode(byte modetoSet, int ctrReg)
```

**byte modetoSet** - To set the mode to operate AD5933. You can choose one of those below to type in.

| Flags           | Function|
|-----------------|---------|
|INIT_START_FREQ  | Initialize with Start Frequency |
|START_FREQ_SWEEP | Start Frequency Sweep |
|INCR_FREQ        | Increment Frequency to measure |
|REPEAT_FREQ      | Repeat measurement in same frequency |
|POWER_DOWN       | into Power-Down Mode |
|STAND_BY         | into Stand-By Mode |
|TEMP_MEASURE     | Measure Temperature (whether the power is on or not) |
For detailed instruction, please refer to the datasheet.

**int ctrReg** (optional) - To minimize I2C transmission workload, programmer can input the current status of control register (0x80). The control register value with up-to-date status must be allowed!
<br/>

Use Example
```C++
AD5933.setCtrMode(INIT_START_FREQ);
AD5933.setCtrMode(TEMP_MEASURE, controlReg);  
```
<br/>
  l. **getGainFactor()** <br/>
Function to get Gain Factor by measuring the magnitude once. It has two forms of inputs. <br/>
**Note1:** The gain factor in this library is a inverse value (reciprocal value) <br/>
**Note2:** This function internally set the status into "Standby" Mode after the execution. Modifying the mode to perform any measurement should be done in sequence as described in datasheet.(Refer Fig 28, Page 22/40)

Declaration
```C++
double AD5933_Class::getGainFactor(double cResistance)
double AD5933_Class::getGainFactor(double cResistance, int avgNum)
double AD5933_Class::getGainFactor(double cResistance, int avgNum, bool retStandBy)
```
**double cResistance** - Takes the calibration resistance. There is a special equation to calculate optimal amount of calibration resistance in AN-1252 from Analog Inc. <br/>
**int avgNum** (optional) - Takes the number for averaging. The function averages measurement of specified times from this variable. Default value is 1. <br/>
**bool retStandBy** (optional) - Takes the boolean value whether this function turn the mode into Stand_By and reset the AD5933 chip. <br/>

Usage Example
```C++
gainFactor1 = AD5933.getGainFactor(2000,4);
gainFactor2 = AD5933.getGainFactor(4700);
gainFactor3 = AD5933.getGainFactor(4700,10,false);
```
<br/>
  m. **performFreqSweep(double, double *)** <br/>
Function to perform frequency sweep.

Declaration
```C++
bool AD5933_Class::performFreqSweep(double gainFactor, double *arrSave)
```
**double gainFactor** - Insert the variable returned from getGainFactor(). Putting arbitrary value defined by user is not recommended. <br/>
**double *arrSave** - Put the name of double-typed array for saving impedance magnitudes. The size should match the number of increment value.

Usage Example
```C++
...
double gainFactor, saveImp[10];
...
AD5933.performFreqSweep(gainFactor,saveImp);
boolean flag1 = AD5933.performFreqSweep(gainFactor,saveImp); 
```
<br/>
  n. **getByte(int)** <br/>
Function to get the value of register.<br/>

Declaration
```C++
int AD5933_Class::getByte(int address)
```
**int address** - Takes the address of register to read. <br/>

Usage Example
```C++
int regVal = getByte(0x80);
int regVal2 = getByte(0x8F);
```
<br/>
  o. **setByte(int, int)** <br/>
Function to set the value of register.<br/>
**Note:** Please be careful to use this function. This function access the register directly. Improper register value results in bug or malfunction of the AD5933 chip. **Read the datasheet carefully to use this funtion.** <br/>

Declaration
```C++
bool AD5933_Class::setByte(int address, int value)
```
**int address** - Takes the address of register to read. <br/>
**int value** - Takes the value to set. <br/>

Usage Example
```C++
boolean val = setByte(0x80, ctrRegVal);
boolean val2 = setByte(0x81, 0x00);
```
<br/>

A. Acknowledge
- Reference: https://github.com/open-ephys/autoimpedance/tree/master/code/ardunio
- I referred and inspired by the Github code above.
- I understand and get some of the idea how the flow goes and applied into some functions in my code.