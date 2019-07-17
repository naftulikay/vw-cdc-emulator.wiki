The upstream C/C++ is fairly complicated in its implementation details, which have been investigated in depth. This document attempts to break down the implementation details into different stages and states.

# Execution Stages

## Boot

FIXME

### Hardware Initialization

FIXME

## Main Loop

FIXME

## Interrupt Service Routine: `INT0_vect`

FIXME

## Interrupt Service Routine: `INT1_vect`

FIXME

# State Machine

## :battery: Powered Off

The initial state before execution begins.

Transitions to:

 - :battery: Powered On

## :battery: Powered On

Execution begins in the `main` method.

Transitions to:

 - :computer: Hardware Initialization

## :computer: Hardware Initialization

Configures the CPU, UART, SPI, register interrupts, enable interrupts, initialize head unit with idle/load disc/idle commands.

Transitions to:

 - :computer: Hardware Initialization, when unable to inita
 - :computer: Main Loop

## :computer: Main Loop