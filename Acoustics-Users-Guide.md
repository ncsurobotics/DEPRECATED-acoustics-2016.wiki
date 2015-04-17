### Introduction
ADC.py contains a class titled ADS7865, which is meant to act as the interface between the user and the ADC on the circuit board. The minimum amount of code to collect a sequence of hydrophone data is shown below


    from ADC import ADS7865
    ADC = ADS7865()
    ADC.preset(0) #Jump to a preset configuration of the ADC
    ADC.Ready_PRUSS_For_Burst()
    y = ADC.Burst()

There are several other functions within the ADS7865 class that may be of interests to us, they are detailed in the next section below.  
## ADC.py
ADC.py currently contains only one class, ADS7865, which allows the user to instantiate an object representing the system ADS7865, an analog to digital converter IC by Texas Instruments. The object incorporates attributes relating to ADC's config, and functions for changing the config as well as functions for collecting a string of samples in realtime.  
### Classes
#### Ready_PRUSS_For_Burst(self, CR=None):
Uploads code to the PRUs such that they are ready to begin collecting samples at any moment. CR (Conversion Rate) is an optional argument that allows the user to overwrite whatever value for conversion rate ADS7865 already has and it will update the self.convRate attribute. Omitting an argument for CR basically tell the program to use whatever is stored in self.convRate as the conversion rate.

#### Burst(self, length=None, n_channels=None, raw=None, fmt_volts=1):
Loads and runs assembly code for collecting a sequence of samples from the ADC.

**Parameters**  
* _length_ : Writes in a new value for how many samples to collect.  
* _n_channels_ : Changes the number of channels the ADC uses in sample collection. Leaving this a the default None just tells the ADS7865 object to use whatever value is set in the self.n_channels attribute.  
* _raw_ : Boolean value dictating the datatype of the return value. Setting this to true causes the function to return integer equaivalents of a 12bit unsigned number for each sample point. Otherwise, the default false will cause the function to return 12bit 2's complement numbers for each sample point.  
* _fmt_volts_ : boolean value, where a True (default) specifies that the user wishes to convert the ADC's 2's complement values into physical voltage values.

#### ADC_Status(self)
Prints some information regarding the ADC's current status.

#### SW_Reset(self):
Resets the ADC to it's initial configuration.

#### EZConfig(self, sel=None):
Method that allows the user directly configure the ADC sequence register. Below is a table explaining the possible configurations

1. 0a/0b differential channel pair
1. 1a/1b differential channel pair
1. 0a/0b differential channel pair w/ sequencer re-init
1. 1a/1b differential channel pair w/ sequencer re-init
1. 0a/0b -> 1a/1b in FIFO style
1. 1a/1b -> 0a/0b in FIFO style

#### Close(self):
Disables control of the ADC.