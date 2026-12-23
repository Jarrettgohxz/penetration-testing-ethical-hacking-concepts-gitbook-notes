# Hardware enumeration

## 1. PCB boards

There appears to be 2 different PCB boards: main Wi-Fi System-on-Chip (SoC) board (with prongs sticking out), that is connected via those prongs to the AC board mounted directly on the casing

> The prongs are labelled as JP3, JP4, and JP5, which we will take a closer look at later on

**1.1 AC board**

* Mounted directly on the casing

<figure><img src="../../../.gitbook/assets/image (287).png" alt="" width="210"><figcaption></figcaption></figure>

**1.2 Main Wi-Fi SoC board (back)**

<figure><img src="../../../.gitbook/assets/image (288).png" alt="" width="286"><figcaption></figcaption></figure>

**1.3 Main Wi-Fi SoC board (front)**

* Front side with prong sticking out (connected to AC board)

<figure><img src="../../../.gitbook/assets/image (289).png" alt="" width="310"><figcaption></figcaption></figure>

The main SoC board contains the following chip components:

* **Processor**: Atheros AR9331-AL3A
* **RAM**: Zentel A3S5640GTP-50L  256 Mbit (32 MB) DDR1 SDRAM volatile memory&#x20;
* **Flash chip**: BH1637 25032CSIG P12132 flash memory 32-Mbit 3V SPI NOR flash memory (8 PIN) - LABELLED "U5"

<figure><img src="../../../.gitbook/assets/image (292).png" alt="" width="188"><figcaption><p>Atheros processor</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (294).png" alt="" width="210"><figcaption><p>RAM</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (295).png" alt="" width="162"><figcaption><p>Flash memory chip</p></figcaption></figure>

The Wi-Fi module is integrated within this System-on-Chip (SoC)

## 2. Mapping the electrical components to power the main Wifi SoC board

Since we are not able to power on the smart plug using the intended method (wall plug) for our testing, we instead need to directly power the main SoC board (the one containing the CPU, RAM, flash memory, etc.) instead

<figure><img src="../../../.gitbook/assets/image (296).png" alt="" width="375"><figcaption></figcaption></figure>

Looking at the SoC board, we can see multiple pads labelled with the "TP" prefix, which most commonly refer to "Test Point". We can identify a few potential Ground and voltage input points. Even though the label is quite obvious, we still have to use a digital multimeter to confirm it



...

Since the external prongs (sticking out from the main SoC board and originally connected to the AC board) requires voltage input from the AC board, atleast one of the wires must be the voltage input, and another for ground





## 3. UART

There are other "TP" prefixed pad labels, which likely indicates UART headers:

* **TP\_O1, TP\_IN1**: TX, RX&#x20;

<figure><img src="../../../.gitbook/assets/image (297).png" alt="" width="375"><figcaption></figcaption></figure>

### 3.1 Confirming the UART TX, RX

Now, we have to confirm the UART TX, RX headers by using a digital multimeter to analyze the resistance and voltage readings

...

### 3.2 Getting a shell

...



## 4. Firmware extraction (C341 flash programmer)



