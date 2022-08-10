## Audio Input  

Sync In - primary will sync to incoming signal if Sync Select is set to Ext  

## Audio Outputs

Modulator Out - output of the modulator oscillator  
Primary Output - final output of the primary oscillator after processing by timbre, symmetry, harmonics, and amp

##  Full list of planned controls

* modulatorCoarseKnob - coarse adjust modulator frequency
* modulatorFineKnob - fine adjust modulator frequency
* modulatorOctaveInput - 1V/octave CV input
* modulatorFrequencyInput - CV input adjusts modulator frequency
* modulatorFrequencyAdjustKnob - attenuates modulatorFrequencyInput
* modulatorFrequencyModAmountKnob - amount of modulation from modulator to frequency of primary
* modulatorAmpModAmountKnob - amount of modulation from modulator to amp
* modulatorTimbreModAmountKnob - amount of modulation from modulator to timbre
* modulatorFrequencyModInput - adjusts modulatorFrequencyModAmount CV input
* modulatorFrequencyModAdjustKnob - attenuates modulatorFrequencyModInput
* modulatorAmpModInput - adjusts modulatorAmpModAmount CV input
* modulatorAmpModAdjustKnob - attenuates modulatorAmpModInput
* modulatorTimbreModInput - adjusts modulatorTimbreModAmount CV input
* modulatorTimbreModAdjustKnob - attenuates modulatorTimbreModInput
* primaryCoarseKnob - coarse adjust modulator frequency
* primaryFineKnob - fine adjust primary frequency
* primaryShapeKnob - adjust waveshape
* primaryOctaveInput - 1V/octave CV input
* primaryFrequencyInput - CV input adjusts primary frequency
* primaryFrequencyAdjustKnob - attenuates primaryFrequencyInput
* primaryShapeModInput - CV input adjusts primary waveshape
* primaryShapeModAdjustKnob - attenuates primaryShapeModInput  
* chaosKnob - adjusts chaos amount  
* chaosInput - CV input adjusts chaos amount  
* timbreKnob - adjusts timbre amount
* timbreModInput - CV input adjusts timbre amount
* timbreModAdjustKnob - attenuates timbreModInput
* symmetryKnob - adjusts symmetry
* symmetryModInput - CV input adjusts symmetry
* symmetryModAdjustKnob - attenuates symmetryModInput
* harmonicsKnob - adjusts harmonics
* harmonicsModInput - CV input adjusts harmonics
* harmonicsModAdjustKnob - attenuates harmonicsModInput
* ampModInput - CV input adjusts amp
* ampModAdjustKnob - attenuates ampModInput  

## Harmonics Processor  
This is intended to emulate the harmonics knob on the Buchla 259's timbre section: it does not affect the signal when centered, only outputs odd harmonics at full counterclockwise, and only outputs even harmonics at full clockwise.  

### Table of Harmonics Processor effects:  

```
1 only odd harmonics are output
5 no effect on signal
10 only even harmonics are output
```

## Primary Waveshape Overhaul  

The following changes are planned for the Primary Waveshape behavior: 

- Primary Waveshape will transition from sine to square to PWM when Primary Wave Select is set to square.  
- Primary Waveshape will transition from triangle to saw to synced saw when Primary Wave Select is set to triangle.  
squarewave knob will change shape from sine to square to pwm  

### Table of primary waveshapes:  
```
SQUARE MODE:
1  SINE
...
5  SQUARE 
6  60% PWM
...
10  PWM 90%  

SAW MODE:  
1  TRI  
..  
5  SAW  
6 SUPERSAW SLIGHT DETUNE  
..  
10  SUPERSAW BIG DETUNE
```