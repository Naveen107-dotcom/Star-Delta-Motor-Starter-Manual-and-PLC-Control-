# Star-Delta-Motor-Starter-Manual-and-PLC-Control-
This GitHub project features a Star-Delta Motor Starter (Manual &amp; PLC control). It reduces motor starting current using the Star configuration then switches to Delta. Includes safety interlocks , schematics , and PLC logic

Star-Delta Motor Starter (Manual and PLC Control)
This repository details the design, assembly, and control logic for a dual-mode Star-Delta Motor Starter. The project was developed for the IA 4202 course at the University of Colombo, Faculty of Technology.


The primary function of this starter is to mitigate the high electrical current surge that occurs when a large induction motor starts. This is achieved by initially connecting the motor windings in the Star configuration, which lowers the voltage across them by approximately 58% to reduce the starting current. After the motor has accelerated, the system automatically transitions to the Delta configuration for full-rated operation.

Shutterstock

Key Features
Dual Control Modes
The system is designed for operational flexibility, supporting two distinct modes:


Manual Control: Logic relies on physical wiring, relays, and a mechanical timer to handle the transition delay.





PLC Control: Logic is implemented via a software Ladder Diagram, utilizing a software timer (TON) for the transition, allowing for easy changes without altering physical wiring.


Contactor Functions
The system uses three main contactors:

KM1 (Main): Connects the main power supply and remains energized during motor run.

KM2 (Star): Active briefly during startup to achieve current reduction.

KM3 (Delta): The run contactor for continuous full-power operation.

Safety Interlocking
A critical safety feature is the interlocking between the Star (KM2) and Delta (KM3) contactors, preventing them from being closed simultaneously (which would cause a short circuit). This was achieved using both electrical interlocks and programmed interlocks in the PLC.



Repository Contents

Schematics: Power Circuit Diagram and detailed Control Circuit Diagram.



Control Logic: PLC Ladder Diagram.


Documentation: Project Report and Component List.

This project provided practical experience in circuit assembly, troubleshooting using indicator lamps , and interfacing a PLC with high-voltage industrial components.
