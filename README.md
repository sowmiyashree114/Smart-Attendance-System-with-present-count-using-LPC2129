RFID-Based Smart Attendance System Using LPC2129

Overview

This project implements a smart attendance system using the LPC2129 ARM7 microcontroller and an RFID reader. The system identifies registered RFID tags, marks student attendance, prevents duplicate attendance and detects unauthorized RFID tags.

A 16×2 LCD displays attendance information, while LEDs and a buzzer provide visual and audible feedback. External interrupts allow the user to display attendance statistics and reset the attendance session.

Objectives

- Automate student attendance using RFID technology.
- Prevent duplicate attendance.
- Detect unauthorized RFID cards.
- Maintain present and absent student counts.
- Display real-time attendance information.
- Implement UART and external interrupt communication.

Hardware Components

- LPC2129 ARM7 Microcontroller
- EM-18 RFID Reader
- 16×2 Alphanumeric LCD
- Green LED
- Red LED
- Buzzer
- Push Buttons
- RFID Tags

Software Requirements

- Embedded C
- Keil µVision
- Proteus 8 Professional
- LPC21xx Header File

Project Files

- rfid.c – Main application containing RFID processing, attendance management and interrupt handling.
- lpc2129.H – LCD, UART reception and timer delay functions.

Features

- RFID-based student identification.
- Automatic attendance marking.
- Duplicate attendance detection.
- Unauthorized RFID detection.
- Real-time present and absent count.
- Attendance session reset.
- LCD-based information display.
- LED and buzzer indication.
- UART interrupt handling.
- External interrupt handling.

Working Principle

1. The RFID reader reads the RFID tag.
2. The tag ID is transmitted to LPC2129 through UART communication.
3. The microcontroller receives the RFID data.
4. The received ID is compared with the registered student database.
5. If the student is registered, the attendance status is checked.
6. If attendance is not marked, the student is marked present.
7. If attendance is already marked, a duplicate attendance message is displayed.
8. If the RFID tag is unregistered, an unauthorized entry alert is generated.

Hardware Connections

- LCD data pins D0–D7: P0.2–P0.9
- LCD RS: P0.10
- LCD Enable: P0.11
- Green LED: P0.18
- Red LED: P0.19
- Buzzer: P0.20
- UART0 TX: P0.0
- UART0 RX: P0.1
- EINT0: P0.1
- EINT1: P0.14

Note: The current configuration assigns P0.1 to both UART0 RX and EINT0. This pin conflict must be corrected before hardware testing.

System Operation

First Valid RFID Scan

- Displays the student name.
- Marks attendance as present.
- Increases the present count.
- Turns on the green LED.
- Generates one beep.

Duplicate RFID Scan

- Displays the student name.
- Displays the MARKED ALREADY message.
- Generates two beeps.

Unauthorized RFID Scan

- Displays UNAUTHORIZED ENTRY.
- Blinks the red LED.
- Generates eight buzzer alerts.

External Interrupt 0

- Displays the total present count.
- Displays the total absent count.
- Generates one beep.

External Interrupt 1

- Resets the attendance session.
- Clears the attendance status.
- Generates one beep.

Attendance Logic

The attendance status of each student is maintained using an array.

- 0: Attendance not marked.
- 1: Attendance already marked.

The present count increases only when a student scans a valid RFID tag for the first time.

Absent Count = Total Students - Present Count

UART Configuration

- Peripheral: UART0
- Data bits: 8
- Parity: None
- Stop bits: 1
- Divisor value: 97
- Reception method: Interrupt-based

The actual baud rate depends on the peripheral clock configuration.

How to Run the Project

1. Open Keil µVision.
2. Create a new LPC2129 project.
3. Add the "rfid.c" source file.
4. Add the "lpc2129.H" header file.
5. Build the project and generate the HEX file.
6. Open Proteus 8 Professional.
7. Design the required hardware circuit.
8. Correct the pin conflict and configure the connections.
9. Load the HEX file into the LPC2129 microcontroller.
10. Run the simulation and test registered and unregistered RFID tags.

Limitations

- Attendance is stored in RAM.
- Attendance data is lost after a reset or power failure.
- Student information is hardcoded.
- No permanent attendance report is generated.
- Blocking delays are used.
- UART and EINT0 pin conflict requires correction.

Future Enhancements

- EEPROM or Flash-based attendance storage.
- Date and time tracking using RTC.
- PC-based attendance reports.
- IoT-based attendance monitoring.
- Support for additional students.
- Non-blocking interrupt handling.
- Wireless attendance monitoring.

Conclusion

This project demonstrates the implementation of an RFID-based smart attendance system using the LPC2129 ARM7 microcontroller. It combines Embedded C, UART communication, GPIO programming, LCD interfacing, timer-based delays and interrupt handling to automate the attendance process.
