Welcome to the ECE287-Final-Project-Truco wiki!
This will go over the criteria mentioned in the report submission page.
Bruin Haley and Ian Rodrigues Kmiliauskis

---

# Truco Card Game Project Documentation

## High-Level Description of the Problem

The goal of this project was to create a working implementation of the Truco card game using a hardware description language (Verilog) for an FPGA. The game is designed to run on a hardware platform with an FPGA (Field-Programmable Gate Array), using multiple components such as VGA display for visual output, an onboard display for scorekeeping, and a control system for managing game logic. The challenge was to develop the necessary hardware for user interaction and manage the complexity of the game’s rules.

## Relevant Background Information

Truco is a traditional South American card game with regional variations. It involves a deck of cards, and players must win rounds by playing cards with higher values or specific combinations. The game’s logic involves managing multiple rounds, keeping track of points, and displaying results to the user. This project focuses on simulating the game's interface and logic on hardware, using FPGA resources to handle the game’s graphical display and scorekeeping. 

The hardware environment for this project consists of an FPGA that handles the VGA output for displaying the game on a monitor and an onboard seven-segment display for showing the score.

## Description of the Design

This project is built using Verilog, which models the functionality of the Truco card game. The design consists of three main modules:

The **Main Module** (project.v) handles the core game logic. It simulates the game rounds, score tracking, and user interactions. The module determines the winner of each round based on the Truco rules and updates the score accordingly. It also interfaces with the VGA driver and onboard display modules to show the results on the screen.

The **VGA Driver** (vga_driver.v) generates the VGA signal to display the game on a monitor. It includes timing generation for horizontal and vertical sync signals, and it updates the pixel coordinates on the screen. This module ensures that the graphical representation of the game is displayed in 640x480 resolution at 60Hz.

The **Onboard Display Driver** (fivedigit_decimal.v) drives a five-digit 7-segment display that shows the current score of the game. The score is displayed in decimal format, with logic to handle negative values if needed.

The entire design was programmed on FPGA hardware. The interaction between these modules allows for a complete Truco game experience with visual feedback.

## Presentation of Results

The final implementation of the Truco card game on FPGA handles all of the following: It correctly tracks game rounds and scores, displays the game status, including player scores and game state, on the VGA monitor, updates the score on the onboard 7-segment display in real-time, and handles negative scores and game state transitions (such as round changes). We also conducted optimizations on the VGA driver to ensure smooth performance, reducing any flicker or delay in the display updates.

## Conclusion

This project demonstrates how hardware design can be used to implement the card game Truco. Through the use of Verilog and FPGA hardware, we were able to achieve a system that not only simulates the game but also displays the results in real-time. The project involved multiple components: the game logic, VGA display, and score tracking, all of which worked together to create an enjoyable interactive experience. The FPGA’s parallel processing capabilities allowed for smooth game execution, and the use of Verilog provided an efficient way to model complex game rules.

## Visual Resources

---- Video of functionality does not currently exist due to outlying issues with our VGA module and integration with the monitor.

---- FSM Developed by Bruin Haley and Ian Rodrigues
![](https://github.com/haleybw/ECE287-Final-Project-Truco/blob/main/FSm.jpg)


## Citations

This project made use of several resources and prior work:

1. **VGA Timing and Display Driver**: The VGA driver design was adapted from a given VGA driver given by a colleague (Grant Watkins) originally developed  and/or integrated to the Intel Cyclone V FPGA platform by ().
   
2. **Seven-Segment Display Driver**: The seven-segment display code was based on existing designs used in class labs developed by us.

3. **Truco Game Rules**: The game logic was adapted from the traditional Truco card game rules commonly used in South America. The FSM was created by Bruin Haley and Ian Rodrigues.

For further information or to extend the project, refer to the README or review the code in the repository.

---

