# Hardware enumeration (JTAG)

<div><figure><img src="../../../.gitbook/assets/image (3) (1).png" alt="" width="261"><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (2) (1).png" alt="" width="302"><figcaption></figcaption></figure></div>



<div><figure><img src="../../../.gitbook/assets/top-wificard-removed1.jpg" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/bottom.jpg" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/top.jpg" alt=""><figcaption></figcaption></figure></div>



## Hardware&#x20;

The following presents the image from the likely JTAG component on this camera. Notice the label "ICE", which commonly refers to **In-Circuit Emulation**. In this case, it indicates the JTAG:

<figure><img src="../../../.gitbook/assets/shapes at 26-12-06 18.20.02.png" alt="" width="375"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (1) (1) (1) (1).png" alt="" width="375"><figcaption><p>Top side of PCB</p></figcaption></figure>

## Initial JTAG mapping

According to the typical 20 pin header layout, there are a few possible arrangements:&#x20;

{% embed url="http://www.jtagtest.com/pinouts/arm20" %}

{% embed url="https://openwrt.org/docs/techref/hardware/port.jtag" %}

<div><figure><img src="../../../.gitbook/assets/image (4) (1).png" alt="" width="156"><figcaption><p>#1-openwrt.org (appears to be MIPS architecture)</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (271).png" alt="" width="266"><figcaption></figcaption></figure></div>

The VATICS Vivaldi component here is the CPU/SoC (System-on-Chip). Even though I was not able to  find details on the specific model D4N3L-010, a Google search indicated that it is likely running an **ARM architecture**

<figure><img src="../../../.gitbook/assets/image (269).png" alt=""><figcaption></figcaption></figure>

**Pin 1** is marked by a square thick pad as we can see on the bottom right:

<figure><img src="../../../.gitbook/assets/shapes at 26-12-06 15.04.38.png" alt="" width="563"><figcaption></figcaption></figure>

The row that aligns with pin 1 (labelled in the diagram as **nTRST** or **VREF** - not confirmed on the actual board) contains the **TDI**, **TDO**, **TMS**, **TCK** headers

> Note that pin 1 may also correspond to **Vcc**, depending on the JTAG style. Refer to the [JTAG notes](https://jarrettgxz-sec.gitbook.io/penetration-testing-ethical-hacking-concepts/iot-hardware-hacking/techniques/jtag) to understand what each means

The following drawing highlights the likely connections from each pin on this row to external resistors:

<figure><img src="../../../.gitbook/assets/shapes at 26-12-06 14.59.43.png" alt="" width="563"><figcaption></figcaption></figure>

The other row contains the **GND** pins:

<figure><img src="../../../.gitbook/assets/shapes at 26-12-06 15.01.46.png" alt="" width="563"><figcaption></figcaption></figure>

## Using multimeter to probe

We will perform the following steps to use a digital multimeter to map out each header:

1. **Identify the GND points on the board (aside from the one on the JTAG headers)**

* I have found the large golden rings along the edge (back side of the board) to be ground pins
* Each of them beeps in continuity test to each other (and also the ethernet metal casing on the front side of the board)

<figure><img src="../../../.gitbook/assets/shapes at 26-12-26 12.02.36.png" alt="" width="375"><figcaption></figcaption></figure>

2. **Identify the JTAG GNDs (top row: 4, 6, 8, 10, 12, 14, 16, 18, 20)**&#x20;

* Set the multimeter to **continuity** mode
* Assuming that the pins on the top row are all GND, we can place one probe on the known GND (found from previous step)
  * The other probe will cycle through each pin on the top row check
  * A 'beep' sound indicates GND

I have found the pins: **4, 6, 8, 10, 12, 14, 16, 18, 20** to be the GND points, which matches the 20 pin ARM JTAG layout

<figure><img src="../../../.gitbook/assets/image (304).png" alt="" width="178"><figcaption></figcaption></figure>



3. **Identify pin 1 (board powered ON)**

* Set the multimeter to **DC voltage** mode
* Place the black probe on GND, and red probe on pin 1:
  * _Pin 1 is Vref_: 3.3V steady output (likely)
  * _PIn 1 is nTRST_: near 0V

Pin 1 shows stable 3.29v on DC voltage when the board is powered on

> Take note to NOT touch 2 pins at once with the red probe

4. **Identify pin 2 (board powered ON)**

* If it does not 'beep', it is not GND and certainly not the JTAG layout as proposed by openwrt.org (refer to image labelled _#1-openwrt.org_ at the top of this section)
* We can test if its the ARM-20 JTAG layout, by checking for Vsupply
  * this is likely since we have identified previously that pin 2 is not GND

Similar to pin2,  pin 2 shows stable 3.29v on DC voltage when the board is powered on

## Likely JTAG layout

<figure><img src="../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

Now, we can enumerate the JTAG headers with a Raspberry Pi Pico. Ensure the following:

1. Pin 1 (Vref) and Pin 2 (Vsupply) should not be connected to the Pi Pico
2. Connect GND on the Pi Pico to the found JTAG GND
3. ...

