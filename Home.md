# Laboratory Report for Lab 4 of BAE305 Spring 2024
# Lab 4 – Go Big: Operational Amplifiers
* By: Noah Gallegos, Andrew Meade
Submitted: 2/24/2025

# Summary
In this lab, we explored the behavior of operational amplifier (op-amp) circuits, including inverting amplifiers, voltage followers, integrators, and differentiators. The main goal was to understand how these circuits work in practice and compare their performance to theoretical predictions. We focused on key characteristics like gain, frequency response, and the relationship of their input and output voltages. 
To do this, we built and tested several circuits. For the inverting amplifiers, we measured input and output voltages across a range of values and compared it with our calculated gain to judge the performance of our circuits and op-amps. We built circuits to test for low gain, moderate gain and high gain to observe the performance of our LM741 Op-Amp and collected data on output voltage with our DMM to compare it with our calculated gain.  We also built a voltage follower to verify its behavior and raised the frequency on the function generator until it no longer matched input and output voltages  to test its frequency limits. For the integrator and differentiator, we tested how they processed different input waveforms from the function generator (sine, square, and triangle waves) and used our oscilloscope to observe how the expected mathematical operations were successfully performed. These tests gave us an overview of several of the ways Op-Amps function and we were able to observe a lot of their functions and some of the limits of their applicability in different scenarios, such as high frequency.

# Assembly Procedures
Before Building circuits we went ahead and measured all of the resistors and capacitors that were needed for this lab:

![IMG_1089](https://github.com/user-attachments/assets/79ef827b-6901-4e8d-801c-9cf59ac7d5eb)

Figure 1: Expected vs actual resistance and capacitance values.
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

Procedure Step 2: To measure the real capacitance of the capacitors, we will use the DMM. First, connect the black and red leads of DMM to the "COM" and "VOhms" output plugs. Then, set the multimeter dial to the ohms setting and press the yellow button located above the dial, this will display the capacitance in Farads. Lastly, touch the two leads to the legs of the capacitor and note the value on the multimeter.

Procedure Step 3: In order to measure the voltage output from the D.C. Power Supply using the DMM, use the two toggle scrolls that control the voltage and current, set the values to the desired values. For this lab, we will be using the lowest current setting (0.250A) and multiple voltages: +1.5V, +7.0V, +12.0V, 3.3/5.0V, and 12V. To connect the D.C. Power supply and the DMM, you must connect the black and red leads of the multimeter to the "COM" and "VOhm" ports and connect the leads (black to black, red to red) of the DMM to the probes from the D.C. Power Supply by using the clamps. To test the first 3 voltages (+1.5V, +7.0V, and +12.0V) you must have the red and black leads of the D.C. Power Supply plugged into the DC supply. Then, set the current to 0.250A and the voltages to the desired values. To test the 3.3/5.0V and 12V, you must change the connections of the leads in the D.C. Power Supply to the area that says 3.3/5.0V and then next the 12.0V area.

Procedure Step 4: 
First, make sure to plug both the function generator and oscilloscope into the outlets and power them on with the switch. After this, using the breadboard and a 10k ohm resistor, connect the resistor to the output of the function generator and set the function generator to produce a 2kHz sine wave of maximum amplitude. Photos below show the overall connection and the function generator. Connect the D.C. Power Supply to the breadboard resistor too. Then, using the scrolls on the oscilloscope and buttons, you will be able to use the cursor to find the amplitude and frequency of the output. For the DMM reading, the DMM dial must be set to AC voltage, and the reading will display the voltage in an RMS value.   
   
# Test Results
1. For the Inverting operational amplifier we observed that the input voltage was very similar to the output voltage, but the signs were flipped. we also noticed that the input voltage was much closer to the power supplies voltage than the output voltage in which we believe its due to the resistance not being 1.
![IMG_1088](https://github.com/user-attachments/assets/f7d46a63-1dc5-41e2-a220-1d8cb14c62af)
Figure 2: Voltage in and out from the Inverting op amp.
![Picture1](https://github.com/user-attachments/assets/5aec9786-2f0e-4a54-9bf3-ae1028da9715)
Figure 3:Graph showing our calculated V-out as orange line vs actual data as blue dots

2-3. After calculating the expected gain and comparing it with the measured (found from the ratio of resistance) we found that the moderate gain was on 
par with the expected values. However, when comparing our high gain voltages we found a huge difference in the expected and measured. There was almost a 10x difference which is most likely due to poor reading of the o-scope on our part, but could also be a result of "voltage saturation" occurring as we reach the higher limits of this component's abilities. However, we still had a significant gain which is true for a high gain op amp.

![IMG_1089](https://github.com/user-attachments/assets/cf25f99a-3485-40e5-b95c-27c005496b93)
Figure 4: Expected gain vs Actual between the moderate and high gain op amps.
4. After setting up the voltage follower operational amplifier, our goal was to achieve a neutral gain, meaning the output voltage should exactly match the input voltage. Our results confirmed this expectation-our measure output voltage was nearly identical to the input voltage!
![IMG_1091](https://github.com/user-attachments/assets/86b71ca6-af1e-454e-89bb-801f02cdcda6)
Figure 5: Voltage in and out readings and the gain of the voltage follower circuit

5. The next circuit was the integrating op-amp, designed to compute the integral of the input signal. We successfully demonstrated this, as the waveform observed matched the expected integral of the input signal
![image](https://github.com/user-attachments/assets/29f37928-1a5d-4178-9a20-36d992d11da5)
Figure 6: Sine wave vs its integration, the cosine wave

![image](https://github.com/user-attachments/assets/e7587a48-4667-46ce-9614-f4be5b5995fb)
Figure 7: Square wave vs its integration, triangular wave

![image](https://github.com/user-attachments/assets/cd2d9bb1-af6c-4d80-813c-fd3f3254a4d3)
Figure 8: Triangular wave vs its integration, sine wave

6. Finally, the differentiating op-amp functions similarly to the integrating op-amp, but instead of computing the integral, it calculates the derivative of the input signal. We successfully observed this behavior on the O-scope.

![image](https://github.com/user-attachments/assets/83fea2e8-e93f-4f92-af9f-c2e3bc630727)
Figure 9: Sine wave vs its derivative, cosine wave

![image](https://github.com/user-attachments/assets/483eab36-7019-4dc6-9a63-f5e97ee1a79b)
Figure 10: Triangle wave vs its derivative, square wave

![image](https://github.com/user-attachments/assets/cf05739d-b6d4-431d-ba80-04b67f0e216a)
Figure 11: Square wave vs its derivative (tangent) (sourced from the [internet](https://www.testandmeasurementtips.com/demonstration-integration-and-differentiation-circuits-faq/)


# Discussion
**Q1:** The unity gain and moderate gain amplifiers worked well, with results very close to the theoretical values(fig.3). However, the high-gain amplifier was way off(fig.4), likely because the output hit the op-amp’s maximum voltage limit and couldn’t go higher. Within our margin of error, we would consoder the first two circuits successful, with the high-gain circuit there was an error in our measurement or we reached max capacity for our op-amp. 

**Q2:** Op-amps like the LM741 can’t output voltages higher than their supply voltage. In our lab, this meant the output started to skew from expected values when it got too close to ±15V, especially in the high-gain circuit where we didn't reach nearly what we expected, while still achieving a higher gain than the other circuits. This limit and its results are important to keep in mind when designing circuits to avoid unexpected behavior. 

**Q3:** The LM741 is mostly symmetric, meaning it works similarly for positive and negative voltages. In our tests, we didn’t notice any big differences between the two. However, at very high gains or near the voltage limits, small asymmetries might show up due to minor imperfections in the op-amp

**Q4**: Our differentiating and integrating op-amps were able to successfully complete the expected operations. Our differentiator circuit was able to successfully show us the derivative wave-forms of all three inputs. Our sin wave was transformed into an inverted cosine wave(fig.9), our triangle wave was differentiated into a square wave(fig.10), reflecting its mostly constant rate of change with jumps into positive or negative slope, and our square wave was differentiated into a line with large spikes and dips representing its abrupt changes in value(fig.11). Our integrator circuit transformed our sin wave into a cosine wave(fig.6), not inverted this time, our square wave was integrated into a triangle wave, the opposite of the differentiation above,(fig.7) and our triangle wave was integrated into a smooth parabolic wave(fig. 8), as expected.

# Conclusion
This lab was a great opportunity to see op-amp circuits in action and understand their practical applications. One of the key takeaways was how closely the experimental results matched the theoretical predictions for gain in the inverting amplifiers. Another important lesson was how different circuits, like the integrator and differentiator, process signals in unique ways. We got to see several different functions of these circuits and visualize their resulting outputs with a number of different methods. Seeing the input and output waveforms for sine, square, and triangle waves helped us visualize the mathematical operations these circuits perform, and helped us directly see the mathematical operations being performed.  However, we also observed some limitations, like the 741 op-amp’s frequency constraints.  In that respect, the lab reinforced the importance of considering real-world factors like component tolerances and frequency limits when designing circuits. These insights are directly applicable to engineering tasks like signal processing, filtering, and amplification. Overall, it was fascinating to see how this one components can be utilized in a number of complex and highly practical ways, just by manipulating the circuit around it.