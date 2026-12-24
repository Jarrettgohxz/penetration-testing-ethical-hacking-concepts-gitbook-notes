# JTAG

JTAG (Joint Test Action Group) is a hardware interface and industry standard (**IEEE 1149.1)** used to test printed circuit boards (PCBs), program chips, and debug embedded devices. It allows engineers to check connections and talk to internal chip logic through a serial port without needing physical test probes on every pin

From an IoT hacking perspective, it can be used to extract/flash firmware, or perform kernel-level debugging

{% embed url="https://www.xjtag.com/about-jtag/what-is-jtag/" %}

It will appear as 2 rows of 4-10 aligned pins. Refer to the [case study ](https://jarrettgxz-sec.gitbook.io/penetration-testing-ethical-hacking-concepts/iot-hardware-hacking/techniques/jtag/case-study-vivotek-pt7317-network-camera)on the Vivotek PT7317 camera

<figure><img src="../../../.gitbook/assets/image (6).png" alt="" width="500"><figcaption></figcaption></figure>

## 1. JTAG boundary scan

A method for testing electrical connections on a printed circuit board (PCB) and debugging or programming chips without needing physical test probes on every pin. The central JTAG components connects via the bus to every chip on the PCB, and allows probing/testing from one central point

* it connects via a daisy-chain method
  * a wiring scheme where devices are connected in a single continuous line or loop
* it can only connect to JTAG-compliant chips

## 2. Test Access Port (TAP)

The Test Access Port (TAP) defines the headers on the JTAG interface itself: **TCK**, **TMS**, **TDI**, **TDO**, **TRST**, etc. and appears as two rows of 4-6 pins aligned in parallel

* different manufacturers may define their own arrangement of the headers, but the core TAP specifications remain the same

### 2.1 Signals used by TAP

> **Key terminologies**:
>
> * **Internal JTAG TAP controller:** A dedicated hardware logic block fabricated directly inside the silicon of the target chip
> * **External JTAG controller/programmer/debugger**: The external hardware adapter plugged into the host computer that generates signals such as TCK clock, drives voltage for TMS, etc.&#x20;

1. **Test Clock Input** (**TCK**)

* the input clock signal that defines how often the TAP controller will take a single action (jump to the next state in the state machine)
* the clock speed is not specified by the JTAG standard
  * the device performing the JTAG test can control it

> Note: The **TCK** input is initiated by the external JTAG controller



2. **Test Mode Select** (**TMS**)

* an input (from the external JTAG controller) that controls the current state of the Finite State Machine (FSM)
* on each beat of the clock, the internal JTAG TAP controller will check the voltage on the TMS pin
  * the signal will be interpreted as "high" or "low" depending on the voltage threshold

> Note: The **TMS** input is initiated by the external JTAG controller



3. **Test Data Input** (**TDI**)

* the pin that sends data (from the external JTAG controller) into the chip through the pins
* each vendor has to define their own communication protocol over this pin (JTAG standard does not define this)
* the signal presented at **TDI** is sampled on the _rising edge_ of **TCK**
  * _rising edge_ refers to the exact moment when the clock signal switches from "low" (0) to "high" (1) voltage



4. **Test Data Output** (**TDO**)

* the pin that sends data out of the chip to the external JTAG controller
* according to the JTAG standard, changes in the state of the signal driven through **TDO** should occur only on the _falling edge_ of TCK
  * _falling edge_ refers to the exact moment when the clock signal switches from "high" (1) to "low" (0) voltage



5. **Test Reset** (**TRST**)&#x20;

* an optional input that resets the finite state machine to a known good state
* active on "low" (0)
* having the TMS held at "high" (1) for five consecutive cycles invokes a reset too (similar to TRST)

