# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1600" height="946" alt="image" src="https://github.com/user-attachments/assets/a089478a-dea1-44a5-b571-eed8680689da" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
  <img width="1600" height="985" alt="image" src="https://github.com/user-attachments/assets/6f2e8fb4-14c4-4c78-92a7-e2370a26decd" />


  **MODEL GRAPH:**
<img width="1600" height="1163" alt="image" src="https://github.com/user-attachments/assets/2efacfc0-54e3-4516-b434-0b52d23e60bb" />
<img width="1036" height="1402" alt="WhatsApp Image 2026-12-07 at 1 47 27 PM" src="https://github.com/user-attachments/assets/d9beb826-929e-4043-8582-6b1a6eee36e3" />


  **TABULATION:**
 
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/6982f00e-9113-4bc8-a179-d4d78f0ff500" />


**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="878" alt="image" src="https://github.com/user-attachments/assets/15fa54f1-63c4-48d7-b39c-6186442eca02" />


  **MODEL GRAPH:**
<img width="1600" height="1052" alt="image" src="https://github.com/user-attachments/assets/0a9ac1b7-871c-4313-8ff7-a64210dd236f" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/c2483fbf-8adb-430d-9add-69c3dade4069" />


  **TABULATION:**
<img width="1600" height="1264" alt="image" src="https://github.com/user-attachments/assets/759b393a-dd75-4c03-9b71-a9d37c9ea507" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**

<img width="1600" height="1196" alt="image" src="https://github.com/user-attachments/assets/68252c58-c7c6-4331-b939-fd4219c693d2" />

  **MODEL GRAPH:**
<img width="1600" height="915" alt="image" src="https://github.com/user-attachments/assets/aed5d926-5687-4840-ad87-e56ec9b9609d" />

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/972b0e08-b677-4da7-b099-4af0682a544c" />

  **TABULATION:**
<img width="1600" height="1203" alt="image" src="https://github.com/user-attachments/assets/96af4850-4c67-41d2-a9ee-0f6277c3d2e5" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
   
  **Inverting amplifier**
  
  <img width="701" height="411" alt="Screenshot 2026-10-16 212446" src="https://github.com/user-attachments/assets/d2fc2e57-c173-4363-8554-19943eb78f5f" />
  <img width="1898" height="375" alt="Screenshot 2026-10-16 210400" src="https://github.com/user-attachments/assets/70f08863-f585-4d25-9b1f-85f821c7e438" />


  **Non inverting amplifier**
  
  <img width="430" height="388" alt="Screenshot 2026-10-16 212401" src="https://github.com/user-attachments/assets/73ab716f-5831-477b-b9f8-cb51c962e372" />
  <img width="1900" height="359" alt="Screenshot 2026-10-16 212607" src="https://github.com/user-attachments/assets/6c50170c-373f-401a-b350-645cdda413b3" />

  **Differential amplifier**
  
<img width="571" height="255" alt="Screenshot 2026-10-17 092859" src="https://github.com/user-attachments/assets/fce3a9cd-e1b3-4b7c-838e-675662e3a296" />
<img width="1903" height="373" alt="Screenshot 2026-10-17 092831" src="https://github.com/user-attachments/assets/820538d5-22f3-4f6d-8af3-af82f3704aad" />

**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






