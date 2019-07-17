The upstream C/C++ is fairly complicated in its implementation details, which have been investigated in depth. This document attempts to break down the implementation details into different stages and states.

---

**Defined States**

 - :battery: Powered Off
 - :battery: Powered On
 - :computer: Hardware Initialization
 - :satellite: : Head-Unit Initialization 
 - :left_right_arrow: : Send/Receive Commands
 - :arrow_left: : Interrupt `INT0` (Head-Unit Data Input)
 - :arrow_right: : Interrupt `INT1` (UART Events)

A generic state workflow looks like this:

 - power off :point_right: power on
 - power on :point_right: hardware initialization
 - hardware initialization :point_right: head-unit initialization
 - head-unit initialization :point_right: send/receive commands

Interrupts usually happen during the send/receive loop.

---

**Definition of Terms**

<dl>
  <dt>Controller</dt>
  <dd>The device connected to the Arduino over UART. User input events are sent to the controller, and disc/track/time information are sent from the controller to the Arduino to the head unit.</dd>
  <dt>Head Unit</dt>
  <dd>The stereo system in the front of the car which displays the current disc/track/time and receives input from the user such as next/previous track, select CD, etc.</dd>
  <dt>ISR</dt>
  <dd>Interrupt Service Routine</dd>
  <dt>SPI</dt>
  <dd>Serial Port Interface</dd>
  <dt>UART</dt>
  <dd>Universal Asynchronous Receiver/Transmitter</dd>
</dl>

## :battery: Powered Off

The initial Arduino state before powering on.

Transitions to:

 - :battery: Powered On

## :battery: Powered On

Execution begins in the `main` method on the Arduino.

Transitions to:

 - :computer: Hardware Initialization

## :computer: Hardware Initialization

Configures the Arduino CPU, UART, SPI, register interrupts, enable interrupts.

Transitions to:

 - :satellite: Head Unit Initialization

## :satellite: Head Unit Initialization

After initializing the Arduino hardware, if the head-unit is connected, three commands are sent to the head-unit with a slight delay between them:

 - Send Command: CD changer idle.
 - Sleep: 10 milliseconds.
 - Send Command: Load disc.
 - Sleep: 100 milliseconds.
 - Send Command: CD changer idle.

If the head-unit is not on and connected, presumably this part will block trying to bang bits.

After this succeeds, transition to main loop.

Transitions to:

 - :satellite: Head Unit Initialization :repeat: (if unable to initialize)
 - :left_right_arrow: Send/Receive Commands

## :left_right_arrow: Send/Receive Commands

ISRs receive data from UART and SPI. UART commands come _to_ the Arduino over USB to send commands to the head-unit. SPI commands come _to_ the Arduino from the head-unit.

UART commands are received by the Arduino and forwarded to the head-unit over SPI. SPI commands are received by the Arduino and forwarded to the controller over UART.

Example:

 - The disc/track number/current time has changed and the head-unit needs to be updated: the Arduino receives a command over UART and forwards that command to the head-unit over SPI.
 - The user pressed a button on the head-unit: the Arduino receives a command over SPI and forwards that command to the controller over UART USB.

Transitions:

 - :left_right_arrow: Send/Receive Commands :repeat: (as long as the head unit is connected)
 - :satellite: Head Unit Initialization (when the head unit has been disconnected)

## :arrow_left:  Interrupt `INT0` (Head-Unit Data Input)

When data is sent to the Arduino over SPI, this interrupt is called and records individual bits, saving the received command somewhere that the send/receive loop can read them once a full command has been received.

Transitions:

 - None (an interrupt routine resumes the main loop when completed)

## :arrow_right: Interrupt `INT1` (UART Events)

When data is sent to the Arduino over UART, this interrupt is called and records data from UART, saving the data somewhere that the send/receive loop can read them once a full command has been received.

Transitions:

 - None (An interrupt routine resumes the main loop when completed)