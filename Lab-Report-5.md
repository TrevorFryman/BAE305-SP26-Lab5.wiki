# Laboratory 5: Let’s Switch: Transistors as Switches
* Trevor Fryman
* Cole Crumbaker

# Introduction
The goal of this lab is to gain a better understanding of the transistor, potentiometer, and LED by seeing how they effect different circuits. We will be using a multimeter, Ohm's law, and Kirchhoff's voltage and current law to measure the values in different pieces and components of the desired circuits. We will also be seeing how some of the components react with a BJT motor, comparing different speeds to different settings. 
## Objective: Learn to use Diodes, LEDs, and transistors in a basic circuit
# Materials
* Resistors (2.2, 270, 1k ohms), one LED, Sliding Switch, electric motor, NTE 125 diode, a 1k Ohm trimmer potentiometer, and one TIP31C transistor.

# Methods

## Equipment 
* Digital Multimeter
* DC Power Supply
* Breadboard

## Task
* Build several simple circuits using semiconductors.
* Learn about the operation of a transistor.

## Procedures
### Part 1 - LED Driving Circuits
1. Measure actual resistor values and record in Table 1.
2. Build the circuit in Figure 3 and measure voltages at the test points
<img width="336" height="217" alt="image" src="https://github.com/user-attachments/assets/15a7b5ef-a74f-4d9d-89c3-8d97cc62231e" />

> Figure 3: Circuit one from the lab manual.

3. Complete table 2, using the measured voltage value to calculate the current through R1 using Ohm's Law.
> * Do not use the voltage drop across the drop LED in Ohm's Law (you must use a known resistance to calculate the current.
> * Measure each point with respect to ground (T4).
> * Calculate the Voltage Across Values (measured with respect to ground).
> * T1 should be 5V but can vary slightly due to small voltage drops.

4. Build the circuit in Figure 4 and measure the voltage at test points.
<img width="276" height="277" alt="image" src="https://github.com/user-attachments/assets/2d12c8b8-7ef4-4895-a2b1-df1a722eb41e" />

> Figure 4: Transistor Circuit from the lab manual.

5. Complete Table 3.
> * Do not use the voltage drop across the drop LED in Ohm's Law (you must use a known resistance to calculate the current.
> * Measure each point with respect to ground (T4).
> * Calculate the Voltage Across Values (measured with respect to ground).
> * T1 should be 5V but can vary slightly due to small voltage drops.

6. Build the circuit in Figure 5 and measure voltages at each test point.
<img width="257" height="247" alt="image" src="https://github.com/user-attachments/assets/a0ae2dad-bd29-4292-8240-850bbd9f11a1" />

> Figure 5: Transistor circuit to control an LED from the lab manual.

7. Complete Table 4.
> * Turn the LED to the lowest voltage level (Dim LED) and measure.
> * Turn the LED to the highest voltage level (Bright LED) and measure.
> * Pick two "midpoints" between Dim and Bright and measure.
> * Calculate Voltage Across Values.
> * Create four graphs (I-V curve-like showing I-B, I-C, Gain, and VCE vs CT6).

### Part 2 - Motor Driving Circuit
1. Build the circuit in Figure 6.
<img width="277" height="241" alt="image" src="https://github.com/user-attachments/assets/31b2b1c6-3019-426d-bf68-e2400d171233" />

> Figure 6: Motor-controlling circuit from lab manual.

2. Measure voltages at each test point and calculate the currents through various components. Record results in Table 5.
> * Take slow motor measurements at the lowest voltage level when the motor is barely starting to move.
Take fast motor measurements at the lowest voltage level when the motor appears to reach full speed.

# Results
<img width="474" height="157" alt="image" src="https://github.com/user-attachments/assets/f7574999-91e6-4a87-8fa2-df9464448313" />

> Table 1: Actual resistor values.

<img width="739" height="372" alt="image" src="https://github.com/user-attachments/assets/15eb6ae6-78d9-45d4-b91d-4e1890429717" />

> Table 2: Measurements in circuit with LED connected directly to Switch.

<img width="738" height="456" alt="image" src="https://github.com/user-attachments/assets/b59f4399-4508-4719-9a5e-c23c0fadc0a9" />

> Table 3: Measurements on a circuit with an LED connected through a Transistor.

<img width="1265" height="430" alt="image" src="https://github.com/user-attachments/assets/832b54ce-32d3-4c2e-b6d1-a1a467034520" />

> Table 4: Controlling an LED using a Transistor.

In the lab, we were also tasked with creating four separate graphs showing the relationship between the voltage through T6 and four other points for the table 4 values. Below are the generated graphs in excel.

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/3ecbb411-8e2f-492d-9f14-35d735e9ca3f" />

> Graph 1: I-C vs T6 For Table 4

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/a855d485-b783-4096-82ce-fdc928880df9" />

> Graph 2: I-B vs T6 For Table 4

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/565e97f7-687b-479b-af85-f5a218b65f9a" />

> Graph 3: I-Gain vs T6 For Table 4

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/ab0fcb0e-2d81-4d2c-b358-657ed467017c" />

> Graph 4: V-CE vs T6 For Table 4

<img width="1264" height="464" alt="image" src="https://github.com/user-attachments/assets/3af41cb7-9bf0-4443-9cac-535f8f84484b" />

> Table 5: Controlling Motor and Current Speed using a Transistor.

We were also tasked with generating similar graphs as previously mentioned for table 4 with the values found in table 5. Below are the graphs generated using excel.

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/6108f5b3-5c6a-4421-be14-34aff98f536f" />

> Graph 5: I-C vs T6 For Table 5

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/27fd14fe-b6b9-4aeb-81d8-44872ecf2740" />

Graph 6: I-B vs T6 For Table 5

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/b5d2931c-9fe8-4c2e-9d21-3b7dc7e201b3" />

Graph 7: I-Gain vs T6 For Table 5

<img width="600" height="356" alt="image" src="https://github.com/user-attachments/assets/cd826f9f-6a49-4202-b8ed-b8d768dd8c89" />

Graph 8: V-CE vs T6 for Table 5

<img width="500" height="650" alt="image" src="https://github.com/user-attachments/assets/d7247356-0426-49f5-ab71-704e265bb894" />

> Figure 7: Motor-controlling circuit final build


# Discussion
### Discussion Questions:
1. How does the current through the LED compare between circuits 1 and 2?

  The current through the LED of circuit one and circuit 2 should be the same, if not a slightly small drop in current due to the resistance. The current through the LED does not change since it is in series to both ground in the first circuit and then the transistor into ground to the second circuit. The series connection between the two components is what allows this so happen. If they were to be in parallel, then the outcome would be much different.

2. The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region? 

  When the circuit is on and running, we got a voltage VCE to be approximately .006 volts. This is an extremely low number, which can be expected when the transistor is fully saturated. The degree at which the voltage is might be a cause for concern, since it is reading almost nothing fir VCE. This may be an error in measuring the value or it could just prove how precise our transistors voltage is when it is fully saturated.

3. What is the voltage drop (VCE) across the transistor in Q1 when the motor is in the Fast setting? How does this compare with the circuit that drove the LED? 

The voltage drop across the transistor (VCE) when the motor is in the Fast setting came out to be 0.126 volts, which is an acceptable, low number when gaging it based on a near fully saturated transistor. When comparing it to our LED circuit, we can see how the bright LED voltage is nearly identical, coming out to .131 volts. This tells us how they are requiring approximately the same voltage to function at their highest noticeable capacity.

4. How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch can handle up to 200mA and 30V, could it support the motor directly or would the transistor switch be required?

In the fast setting, we found a current of 0.805 mA through the motor. When comparing that to the 8.02 mA of current through the LED, we can see that it is different by about a factor of 10. It is hard to tell if this value was input slightly incorrectly of if that is an actual correlation, but the current through the motor is much smaller than the current through the LED. Seeing as how small these current values are, the switch should be the only thing necessary to support the motor as long as their is enough resistance so it doesn't burn out. Having the transistor would still be useful if other things in the circuit are in need of a lot of current, but if it is just a single switch and motor it shouldn't need it.
> 
# Conclusion 
In conclusion, this lab helped us get a better understanding of how the transistor works, how to set up the motor, and testing the potentiometer on different components. Getting to calculate and find the change in current using the transistor was very helpful in gaining a better understanding in its current amplifying properties. Seeing how large of an change the transistor can make to the current might be of use in potential projects for this class and others. The most "entertaining" part of the lab would definitely be seeing the change in outcome from changing the potentiometer with the LED and motor. Seeing the light dim and brighten as well as the motor speed up and slow down reinforced our understanding of just exactly what effects the potentiometer might have. 