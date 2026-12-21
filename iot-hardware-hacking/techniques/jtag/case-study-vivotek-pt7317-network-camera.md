# Case study: Vivotek PT7317 Network Camera

<div><figure><img src="../../../.gitbook/assets/image (3) (1).png" alt="" width="261"><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (2) (1).png" alt="" width="302"><figcaption></figcaption></figure></div>



<div><figure><img src="../../../.gitbook/assets/top-wificard-removed1.jpg" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/bottom.jpg" alt=""><figcaption></figcaption></figure> <figure><img src="../../../.gitbook/assets/top.jpg" alt=""><figcaption></figcaption></figure></div>



## Hardware&#x20;

The following presents the image from the likely JTAG component on this camera. Notice the label "ICE", which commonly refers to **In-Circuit Emulation**. In this case, it indicates that the JTAG:

<figure><img src="../../../.gitbook/assets/shapes at 26-12-06 18.20.02.png" alt="" width="375"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (1) (1) (1).png" alt="" width="375"><figcaption><p>Top side of PCB</p></figcaption></figure>

## Initial mapping (theoretical)&#x20;

According to the typical 20 pin header layout, there are a few possible arrangements:&#x20;

{% embed url="http://www.jtagtest.com/pinouts/arm20" %}

{% embed url="https://openwrt.org/docs/techref/hardware/port.jtag" %}

<div><figure><img src="../../../.gitbook/assets/image (4) (1).png" alt="" width="156"><figcaption><p>#1-openwrt.org (appears to be MIPS architecture)</p></figcaption></figure> <figure><img src="../../../.gitbook/assets/image (271).png" alt="" width="266"><figcaption></figcaption></figure></div>

The VATICS Vivaldi component here is the CPU/SoC (System-on-Chip). Even though I was not able to  find details on the specific model D4N3L-010, a Google search indicated that it is likely running an ARM architecture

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

1. Identify the GND points on the board (aside from the one on the JTAG headers)

* This will appear as metal shields

...



2. Identify the GND (top row: 2, 4, 6, 8, ...)&#x20;

* Set the multimeter to **continuity** mode
* Assuming that the pins on the top row are all GND, we can place one probe on the known GND (found from previous step)
* &#x20;The other probe will cycle through each pin on the top row check
* A 'beep' sound indicates GND



3. Identify pin 1

* Set the multimeter to **DC voltage** mode
* Place the black probe on GND, and red probe on pin 1:
  * _Pin 1 is Vcc_: 3.3V steady output
  * _PIn 1 is nTRST_: near 0V
* ..

> Take note to NOT touch 2 pins at once with the red probe

4. Identify pin 2

* If it does not 'beep', it is not GND and certainly not the JTAG layout as proposed by openwrt.org (refer to image labelled #1-openwrt.org at the top of this section)
* We can test if its the ARM-20 JTAG layout, by checking for VSUPPLY
* ...

