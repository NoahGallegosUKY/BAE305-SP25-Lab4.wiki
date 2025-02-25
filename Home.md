# Laboratory Report for Lab 4 of BAE305 Spring 2024
# Lab 4 – Go Big: Operational Amplifiers
* By: Noah Gallegos, Andrew Meade
Submitted: 2/24/2025

# Summary
Lab goal; T
# Materials


# Assembly Procedures
**Part 1 - Limits of Op Amps**
1. The first step of this lab was to construct an inverting op amp circuit. the inverting operational amplifier is a configuration where the input signal is applied to the inverting (-) terminal through a resistor, whilst the non-inverting (+) terminal is grounded. the output is fed back to the inverting terminal through another resistor, setting the gain of the circuit.
![IMG_2265](https://github.com/user-attachments/assets/0c8c5985-ef0e-4fe4-988c-7fcbef0cf23d)
Caption: Working Inverting op amp circuit with potentiometer as the 10 kΩ resistor.
2. The next step was constructing a moderate gain op amp. this type of operational amplifier AMPLIFIES the input signal by a factor greater than 1 but not to an excessively high amount. It balances amplification and stability, ensuring that the circuit doesn't suffer from excessive distortion.
![IMG_2266](https://github.com/user-attachments/assets/e03668f0-daf5-4d73-ac0f-8e3466d39dd3)
Caption: Fully functioning moderate gain op amp built.
![IMG_2267](https://github.com/user-attachments/assets/474d3a85-e569-4606-81bf-0eb12c7ce3e7)
Caption: Moderate gain op amp connected to o-scope to measure the voltage gain.
3. After building and measuring the voltage gain from the moderate operational amplifier, the next op amp was the high gain operational amplifier. the amplification that comes from the input signal should be much higher than 1 and exceeds a high amount.
![IMG_1086](https://github.com/user-attachments/assets/18064c64-4ebb-40ab-ac87-ae65c2922f4f)
Caption: Drawing of the oscilloscopes reading when measuring a high-gain operational op amp.

**Part 2: Op Amps and Frequency Responses**
1. In this section we constructed a voltage follower op amp
The setup consisted of a a single resistor with a value of 65kΩ connected with a function generator's voltage output and the op amp's non-inverting input with a single wire directly linking the inverting input to the output terminal. as instructed the function generator was set to 1 kHz and 2 volt sine waves. The o-scope was used to compare the input and outputs gain. we also changed the frequency to see if their was a limit on the 741 operational amplifier.
2. The next operational amplifier was the Integrating amplifier. the setup for this was rather different from the voltage follower op amp where there's in addition of a 1 nano-Farad capacitor in which is in parallel with a resistor (220kΩ). The goal of the integration op amp circuit is to perform mathematical integration of the input signal and its output represents the accumulated sum of the input voltage over time. the frequency on the function generator as well as the voltage peak to peak was 4kHz, and 1V. We also switched between each shaped wave as instructed to
3. The final op amp circuit was  the Differentiating op amp circuit. the change in circuit comes from replacing the resistor found between the input voltage and inverting input pin with a 100 nano-Farad capacitor and also, taking the capacitor that was in parallel out and replacing the resistor with something a tad smaller. using the function generator the frequency was set to 1 kHz and 2V and switched the waves through each shape.

# Test Equipment
1. Fluke 87 V DMM
2. Oscilloscope Tektronix TS2012
3. Function Generator
4. Power Supply

# Test Procedures
Procedure Step 1. To measure the real resistance of each resistor using the DMM, we had to connect the black lead to the "COM" port and the red lead to the "VOhm" port that is directly to the right of the "COM" port. We then selected the "Ohms" setting for the multimeter dial. Then, we placed the leads on each end of the resistor to read the resistance.

Procedure Step 3: To measure the real capacitance of the capacitors, we will use the DMM. First, connect the black and red leads of DMM to the "COM" and "VOhms" output plugs. Then, set the multimeter dial to the ohms setting and press the yellow button located above the dial, this will display the capacitance in Farads. Lastly, touch the two leads to the legs of the capacitor and note the value on the multimeter.

Procedure Step 5: In order to measure the voltage output from the D.C. Power Supply using the DMM, use the two toggle scrolls that control the voltage and current, set the values to the desired values. For this lab, we will be using the lowest current setting (0.250A) and multiple voltages: +1.5V, +7.0V, +12.0V, 3.3/5.0V, and 12V. To connect the D.C. Power supply and the DMM, you must connect the black and red leads of the multimeter to the "COM" and "VOhm" ports and connect the leads (black to black, red to red) of the DMM to the probes from the D.C. Power Supply by using the clamps. To test the first 3 voltages (+1.5V, +7.0V, and +12.0V) you must have the red and black leads of the D.C. Power Supply plugged into the DC supply. Then, set the current to 0.250A and the voltages to the desired values. To test the 3.3/5.0V and 12V, you must change the connections of the leads in the D.C. Power Supply to the area that says 3.3/5.0V and then next the 12.0V area.

Procedure Step 6: 
First, make sure to plug both the function generator and oscilloscope into the outlets and power them on with the switch. After this, using the breadboard and a 10k ohm resistor, connect the resistor to the output of the function generator and set the function generator to produce a 2kHz sine wave of maximum amplitude. Photos below show the overall connection and the function generator. Connect the D.C. Power Supply to the breadboard resistor too. Then, using the scrolls on the oscilloscope and buttons, you will be able to use the cursor to find the amplitude and frequency of the output. For the DMM reading, the DMM dial must be set to AC voltage, and the reading will display the voltage in an RMS value. 
  
   
# Test Results
The results obtained for step 1 and step 2 of this lab are in the photo of the table below: 

![image](https://github.com/user-attachments/assets/5da1d38e-8a84-4706-97b3-4ad9608ca4a7)
Caption: Table that reads the color code of resistor, expected resistance, minimum and maximum values within tolerance, measured resistance, and if the resistor was within the range or not. The resistance of the cables was found to be 0.03 Ohms. 

The results obtained for the capacitance of the four resistors (results from steps 3 and 4) are in the table below: 

![image](https://github.com/user-attachments/assets/f5629a8c-9629-4b9c-9c50-5690c72611a6)
Caption: Table that includes the capacitor number, capacitor expected value, range of capacitance, and the measured value of the capacitor.
 
The results for the fifth step of the procedure that involved using the D.C. Power Supply are listed below in a table format: 

![image](https://github.com/user-attachments/assets/d0c8f92a-a644-46b0-a517-d197756cd028)
Caption: Table 3 includes the current, voltage on the power supply, and the voltage read by the DMM. 

The results for the sixth step of the procedure that involved the oscilloscope and function generator are listed below in the table:
 
![image](https://github.com/user-attachments/assets/079b0fbd-25cf-4a46-bd19-c2499865e8c1)
Caption: Table four shows the four different ways to find the amplitude and frequency of the function generator output, using multiple methods. The DMM reads the output voltage in RMS. The formula for RMS voltage is RMS = Vpeak/sqrt(2). 



# Discussion
**Q1:** During our attempt at measuring the voltage via the D.C power supply and using the DMM, our readings were almost exactly if not within ±0.1 of one another. These two instruments agree because the D.C power supply outputs constant voltage and the DMM reads the direct voltage difference. The difference between the two could be due to the cables from the DMM or the DMM reader. Since the values were very close, it is likely due to the small voltage drop that occurs in the cables, which leads to a small difference between the D.C. Power Supply and the reading on the DMM. 

**Q2:** When using the oscilloscope and DMM simultaneously and comparing their values they both agreed on their voltage values. The reason for that is the both measure electrical signals accurately in their own respected ways. Due to DC not changing over periods of time, the DMM and Oscilloscope should and did output the same voltage values. There was a slight variation between the methods of measurement, but this can be accounted for by user error. In the first two types of measurement, the user had to estimate the number of boxes that the amplitude and frequency made up, and also where the peaks and how far one period of the sine wave was. For the measurement button, that was the exact amplitude and frequency and cut out the user error. For the measurement with the DMM, the value was read in RMS, but after converting to the Vpeak, the value was very close to the readings on the oscilloscope. 

# Conclusion
