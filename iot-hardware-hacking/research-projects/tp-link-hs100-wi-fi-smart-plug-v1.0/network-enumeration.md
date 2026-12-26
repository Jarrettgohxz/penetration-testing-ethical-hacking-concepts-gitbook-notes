# Network enumeration

After powering on the main SoC board, we can connect to the Wi-Fi AP started by default on the smart plug (SSID: **TP-LINK\_Smart\_Plug\_XXXX**)

<figure><img src="../../../.gitbook/assets/image (1) (1).png" alt="" width="188"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (2).png" alt="" width="188"><figcaption></figcaption></figure>

Retrieve an IP address using the `dhclient` tool, and perform some Nmap scan to discover the open TCP/UDP ports

```shellscript
$ dhclient <iface>
```

<figure><img src="../../../.gitbook/assets/image (1).png" alt="" width="563"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (3).png" alt="" width="563"><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/image (290).png" alt="" width="563"><figcaption></figcaption></figure>

The output from the Nmap `-A` shows TCP/9999 open, with the MAC address and Linux version. Found ports/services:

* TCP/9999: used by the proprietary TP-Link protocol for setup and configuration
* UDP 67, 32769







