# 🔥 Additional IoT Hacking Techniques

## <mark style="color:red;">**--— COMING SOON! -----—**</mark>&#x20;

## 1. **Advanced firmware techniques**

* **Firmware modification & re-flashing**
  * How to insert custom logic into firmware images and flash it back onto the physical memory chip for persistence
* **Case study 1 (Linksys E1200)**: How to create a persistent backdoor on the device by modifiying original firmware image
  * startup binary hijacking
  * NVRAM, bootloader corruption (for persistence across factory resets)
* **Case study 2 (Linksys E1200)**: How to create a persistent backdoor on the device via nvram corruption&#x20;
  * how to investigate a command injection vulnerability that modifies the nvram configuration value
  * understand how the nvram persists across reboot to provide a persistent backdoor
* **Firmware extraction:** How to retrieve firmware image from the physical device
  * UART debug console: Linux device blocks
  * Specialized hardware tools (eg. CH341A, Raspberry Pi)
  * Official vendor webpage

## **2. Raspberry Pi**&#x20;

* How to use Raspberry Pi (version 5) as an IoT hacking bridge between device and host (your machine)
  * How to setup SSH on Raspberry Pi and connect to it remotely (without an additional monitor screen
* How to emulate physical environment on a Raspberry Pi
  * Bare-metal OS flashing (requires compilation for ARM)
  * Firmware emulation
* How to use Raspberry Pi as an UART/JTAG interface

## **3. Wireless attacks**&#x20;

* cracking WPS key
* evil twin

## **4. Man-in-the-Middle (MitM) attacks**&#x20;

* **Case study (Linksys E1200)**:&#x20;
  * cracking WPS key to join the Wi-Fi network
  * exploiting vulnerability on gateway router's LAN interface to establish MiTM on the internal network
  * &#x20;serving fake websites to internal network hosts (DNS spoofing)
* HTTPS certificate bypass (social engineering)

## **5. Bypassing restricted UART**

* **Case study (Nokia Wifi Beacon 1)**: learn how to bypass a password protected UART console via a modified Data Tree Blob (DTB) file
  * how to modify the `init` argument (`init=/bin/sh`) in the DTB and load it into device memory

## **6. Joint Test Action Group (JTAG)**

* How to use a Raspberry Pi Pico 2 as a tool to interface with JTAG
* ...



