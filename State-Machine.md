The upstream C/C++ is fairly complicated in its implementation details, which have been investigated in depth. This document attempts to break down the implementation details into different stages and states.

**Defined States**

 - :battery: Powered Off
 - :battery: Powered On
 - :computer: Hardware Initialization
 - :computer: Head-Unit Initialization 
 - :computer: Main Loop
   - :computer: Send Command to Head-Unit
   - :computer: Receive Command from Head-Unit
 - :computer: Interrupt `INT0` (Head-Unit Data Input)
 - :computer: Interrupt `INT1` (UART Events)

## :battery: Powered Off

The initial state before execution begins.

Transitions to:

 - :battery: Powered On

## :battery: Powered On

Execution begins in the `main` method.

Transitions to:

 - :computer: Hardware Initialization

## :computer: Hardware Initialization

Configures the Arduino CPU, UART, SPI, register interrupts, enable interrupts.

Transitions to:

 - :computer: Head Unit Initialization

## :computer: Head Unit Initialization

After initializing the Arduino hardware, if the head-unit is connected, three commands are sent to the head-unit with a slight delay between them:

 - Send Command: CD changer idle.
 - Sleep: 10 milliseconds.
 - Send Command: Load disc.
 - Sleep: 100 milliseconds.
 - Send Command: CD changer idle.

If the head-unit is not on and connected, presumably this part will block trying to bang bits.

After this succeeds, transition to main loop.

Transitions to:

 - :computer: Head Unit Initialization :repeat: (if unable to initialize)