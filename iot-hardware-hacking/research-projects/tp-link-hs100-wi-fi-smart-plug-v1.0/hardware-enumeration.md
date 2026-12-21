# Hardware enumeration

## 1. PCB boards

There appears to be 2 different PCB boards: main Wi-Fi System-on-Chip (SoC) board (with prongs sticking out), that is connected via those prongs to the AC board mounted directly on the casing

> The prongs are labelled as JP3, JP4, and JP5, which we will take a closer look at later on

**1.1 AC board**

* Mounted directly on the casing

<figure><img src="../../../.gitbook/assets/image (287).png" alt="" width="210"><figcaption></figcaption></figure>

**1.2 Main Wi-Fi SoC board (back)**

<figure><img src="../../../.gitbook/assets/image (288).png" alt="" width="286"><figcaption></figcaption></figure>

**1.3 Main Wi-Fi SoC board**

* Front side with prong sticking out (connected to AC board)

<figure><img src="../../../.gitbook/assets/image (289).png" alt="" width="310"><figcaption></figcaption></figure>

The main SoC board contains the following chip components:

* **Processor**: Atheros AR9331-AL3A
* **RAM**: Zentel A3S5640GTP-50L  256 Mbit (32 MB) DDR1 SDRAM volatile memory&#x20;
* **Flash chip**: BH1637 25032CSIG P12132 flash memory 32-Mbit 3V SPI NOR flash memory (8 PIN) - LABELLED ‘U5

The Wi-Fi module is integrated within this System-on-Chip (SoC)

## 2. UART



## 3. SPI NOR flash memory



## 4. Powering the main Wifi SoC board&#x20;

Since we are not able to power on the smart plug using the intended method (wall plug) for our testing, we instead need to directly power the main SoC board (the on containing the CPU, RAM, flash memory, etc.) instead



