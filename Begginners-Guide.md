# tutorial

### Introduction
ADC.py contains a class titled ADS7865, which is meant to act as the interface between the user and the ADC on the circuit board. 

'''
from ADC import ADS7865
ADC = ADS7865()
ADC.preset(0) #Jump to a preset configuration of the ADC
ADC.Ready_PRUSS_For_Burst()
ADC.Burst()
'''

### 