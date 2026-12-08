# EXP-Eight
Aim
To interface a buzzer with the 8051 (AT89C51) microcontroller and control the buzzer using a push-button switch.
Apparatus Required
• AT89C51/AT89S52 Microcontroller • Proteus Professional • Keil µVision IDE • BC547 NPN Transistor • 330 Ω Resistor • Push Button Switch • Buzzer • 0.1 µF Capacitor • Power Supply (+5 V)

Pin Connections
Component	8051 Pin / Connection	Description
Push Button	P1.4	Digital input
Buzzer Driver	P3.2	Digital output to BC547 base through 330 Ω resistor
BC547	Collector → Buzzer, Emitter → GND	Switching transistor
Buzzer	+5V and BC547 Collector	Audible output
Reset	RST	Reset network
Theory
The 8051 microcontroller cannot directly drive most buzzers because of current limitations. A BC547 transistor is used as a switching device. When Port 3.2 becomes HIGH, the transistor turns ON and current flows through the buzzer, producing sound. When Port 3.2 is LOW, the transistor turns OFF and the buzzer remains silent.

Algorithm
Start the program.
Configure P1.4 as input and P3.2 as output.
Read the push-button status continuously.
If P1.4 = 1, make P3.2 = 1 to turn ON the buzzer.
If P1.4 = 0, make P3.2 = 0 to turn OFF the buzzer.
Repeat continuously.
8051 Assembly Language Program
Program objective: Read the switch connected to P1.4 and control the buzzer connected to P3.2.

ORG 0000H

       CLR     P1.4

BACK:   CLR     P3.2

WAIT:   JNB     P1.4, WAIT
       SETB    P3.2
       ACALL   DELAY

WAIT1:  JB      P1.4, WAIT1
       SJMP    BACK

DELAY:
       MOV     R0, #255
HERE1:  MOV     R1, #255
HERE:   DJNZ    R1, HERE
       DJNZ    R0, HERE1
       RET

       END
       Program Explanation
Instruction

Function

ORG 0000H
Places the program starting address at memory location 0000H.

CLR P1.4
Initially clears the switch input pin P1.4.

CLR P3.2
Turns OFF the buzzer connected to P3.2.

JNB P1.4, WAIT
Waits while P1.4 is LOW. The program continues when the switch input becomes HIGH.

SETB P3.2
Makes P3.2 HIGH and turns ON the buzzer.

ACALL DELAY

Calls the delay subroutine.

JB P1.4, WAIT1
Keeps checking the input while P1.4 remains HIGH.

SJMP BACK
Returns to the beginning and turns OFF the buzzer after the switch is released.

DJNZ R1 / DJNZ R0
Creates a software delay using two nested loops.

RET
Returns from the delay subroutine.

END
Marks the end of the assembly program.

Procedure
Create a new 8051 project in Keil µVision and select the AT89C51/AT89S52 device.

Create an ASM source file and enter the given assembly program.

Build the project and generate the HEX file.

Open the supplied Proteus circuit and double-click the microcontroller.

Load the generated HEX file into the Program File field.

Set a suitable crystal frequency and run the simulation.

Operate the switch connected to P1.4 and observe the buzzer connected through the BC547 transistor.

Expected Result
When the push button connected to P1.4 is pressed, the buzzer sounds. When the push button is released, the buzzer stops. The Proteus simulation verifies successful interfacing of the buzzer with the 8051 microcontroller.
https://private-user-images.githubusercontent.com/227089966/708868524-23319448-9319-4b34-82b5-de63a9bf3640.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTY3MTczNTYsIm5iZiI6MTc5NjcxNzA1NiwicGF0aCI6Ii8yMjcwODk5NjYvNzA4ODY4NTI0LTIzMzE5NDQ4LTkzMTktNGIzNC04MmI1LWRlNjNhOWJmMzY0MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwOFQwODA0MTZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kZDU5OTQyYTE5MjZiMjViNGQ5ODQ2NDYzNjhmMDVkMDVjMjYyNzE0ZThiY2FlODYyNGFlM2YyMmY4ZWZjZWY4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.0dOu8vSv8dLgUQzsir7UbXIoP7WyvUGaBE3nGJNZ9nQ
https://private-user-images.githubusercontent.com/227089966/708868643-2348ccbb-1b2d-4811-bbc3-26fab23349ed.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTY3MTczNTYsIm5iZiI6MTc5NjcxNzA1NiwicGF0aCI6Ii8yMjcwODk5NjYvNzA4ODY4NjQzLTIzNDhjY2JiLTFiMmQtNDgxMS1iYmMzLTI2ZmFiMjMzNDllZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIwOFQwODA0MTZaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hOGQyYTY1YzUzNWRiOWQ0ZDM1NTRjMjVmYmU5NWFhNjlhNGNhZTgzMTBmMDRkZmM0ZGYyNjFjYzExMzY3NWQ0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.hasKKe7_Deuwq3do52OKXqUaKcOnNSMA1rIL0OAlm00
