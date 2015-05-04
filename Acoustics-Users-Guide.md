# Introduction
ADC.py contains a class titled ADS7865, which is meant to act as the interface between the user and the ADC on the circuit board. The minimum amount of code to collect a sequence of hydrophone data is shown below


    from ADC import ADS7865
    adc = ADS7865()
    adc.preset(0) # Jump to a preset configuration of the ADC
    adc.ready_pruss_for_burst()
    y = adc.burst()

There are several other functions within the ADS7865 class that may be of interests to us, and they are detailed in the next section below.  

# ADC.py
ADC.py currently contains only one class, ADS7865, which allows the user to instantiate an object representing the system ADS7865, an analog to digital converter IC by Texas Instruments. The object incorporates attributes relating to ADC's config, and functions for changing the config as well as functions for collecting a string of samples in realtime.  

## Class: ADS7865
#### ready_pruss_for_burst(self, cr=None):
Uploads code to the PRUs such that they are ready to begin collecting samples at any moment. cr (Conversion Rate) is an optional argument that allows the user to overwrite whatever value for conversion rate ADS7865 already has and it will update the self.conversion_rate attribute. Omitting an argument for cr basically tells the program to use whatever is stored in self.conversion_rate as the conversion rate.

#### burst(self, length=None, n_channels=None, raw=None, fmt_volts=1):
Loads and runs assembly code for collecting a sequence of samples from the ADC.

**Parameters**  
* _length_ : Writes in a new value for how many samples to collect.  
* _n_channels_ : Changes the number of channels the ADC uses in sample collection. Leaving this a the default None just tells the ADS7865 object to use whatever value is set in the self.n_channels attribute.  
* _raw_ : Boolean value dictating the datatype of the return value. Setting this to true causes the function to return integer equivalents of a 12bit unsigned number for each sample point. Otherwise, the default false will cause the function to return 12bit 2's complement numbers for each sample point.  
* _fmt_volts_ : boolean value, where a True (default) specifies that the user wishes to convert the ADC's 2's complement values into physical voltage values.

#### adc_status(self)
Prints some information regarding the ADC's current status.

#### sw_reset(self):
Resets the ADC to it's initial configuration.

#### ez_config(self, sel=None):
Method that allows the user directly configure the ADC sequence register. Below is a table explaining the possible configurations

1. 0a/0b differential channel pair
1. 1a/1b differential channel pair
1. 0a/0b differential channel pair w/ sequencer re-init
1. 1a/1b differential channel pair w/ sequencer re-init
1. 0a/0b -> 1a/1b in FIFO style
1. 1a/1b -> 0a/0b in FIFO style

#### config(self, cmd_list):
Method that takes a list of hex values (cmd_list) and bitbangs the ADC accordingly. User may refer to the ADS7865 datasheet for an explanation of what these hex values actually mean.

#### update_sample_rate(self, sr):
Updates the sampling rate of the ADC to have float(SR) samples per second.  

#### close(self):
Disables control of the ADC.

#### read_seq(self):
Reads the sequence register of the ADC and prints the resulting 12 bit binary word. Refer table 9 through 13 in the [ADS7865 Datasheet](http://www.ti.com/lit/ds/sbas441c/sbas441c.pdf) for information on how to interpret that 12 bit binary for. For the sake of example, 
    
    >> ADS7865.read_seq()
    ADS7865: Databus cmd 000100000110 has been sent.
    Config of sequencer: 001000110001

The 001000110001 output means that
* There will be an individual BUSY and CONST' signal on each conversion
* The sequencer has a length of 2... meaning that there will be 2 conversion per sequence.
* Conversion 1 will be on (differential) channels CHA0 and CHB0.
* Conversion 2 will be on (differential) channels CHA1 and CHB1.
* The sequence Position/Head is currently on conversion 1.

Let's do another example

    >> ADS7865.read_seq()
    ADS7865: Databus cmd 000100000110 has been sent.
    Config of sequencer: 000000000001

The output 000000000001 means that the sequencer is not activated.

And one more example

    >> ADS7865.read_seq()
    ADS7865: Databus cmd 000100000110 has been sent.
    Config of sequencer: 001011000001

The 001011000001 output means that
* There will be an individual BUSY and CONST' signal on each conversion
* The sequencer has a length of 2... meaning that there will be 2 conversion per sequence.
* Conversion 1 will be on (differential) channels CHA1 and CHB1.
* Conversion 2 will be on (differential) channels CHA0 and CHB0.
* The sequence Position/Head is currently on conversion 1.

#### read_dac(self):
Reads the ADC's internal DAC/reference register and prints the resulting 12 bit binary word along with the physical real world voltage it represents. It also updates several internal attributes important to an accurate ADC measurement. Consulting the following equation that is true for all n-bit ADCs:  

![ADC equation](http://latex.codecogs.com/gif.latex?%5Cfrac%7BCode%5C_Vout%7D%7BV_%7Bin.ADC%7D%7D%20%3D%20%5Cfrac%7B2%5En%7D%7BV_%7Bref%7D%7D%5C%20%5Cleft%20%5B%5Cfrac%7Bbits%7D%7Bvolt%7D%20%5Cright%20%5D)  

the voltage printed in read_dac(...) represents Vref in our system.

#### generate_matching_time_array(self, M):
For plotting signals in the time domain, this function Looks at it's sampling parameters, and generate a numpy array of length M to corresponds with M samples of data per channel