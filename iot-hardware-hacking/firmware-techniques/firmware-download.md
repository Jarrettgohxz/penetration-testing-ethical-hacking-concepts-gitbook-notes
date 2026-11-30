# Firmware download

### \*\*Safety Notice

> Take precaution when interacting with links provided in this page. I have simply listed out those that were found from Google dorking, but have not checked for authenticity or presence of malware, etc.

#### 1.1 Public FTP (for most brands and models)

{% embed url="http://ftp.ufanet.ru/pub/firmware/" %}

{% embed url="https://holeinthewall4u.com/advanced_router_maintenance/gakinaction.ddns.net_big_folders/OEM_Firmware/" %}

#### 1.2 Others

{% code title="google dork" %}
```
site:sourceforge.net <model>

# eg.
site:sourceforge.net linksys e1200
```
{% endcode %}

### 2. Linksys

#### 2.1 Firmware download

> Refer to the case study on [Linksys E1200](https://jarrettgxz-sec.gitbook.io/penetration-testing-ethical-hacking-concepts/iot-hardware-hacking/research-projects/linksys-e1200-v2/1.-initial-research-osint#id-3.-firmware-downloads-google-dorks)

The firmware were found to be available at the following URL structures:

```
https://downloads.linksys.com/downloads/firmware/FW_MODELNAME_VERSION_RELEASEDATE.bin
https://downloads.linksys.com/support/assets/firmware/FW_MODELNAME_VERSION_RELEASEDATE.bin
```

With this information, we can craft the wayback machine CDX APIs to find firmware links that are not indexed anymore on the public internet:

**Wayback CDX API query:**

> Replace **MODELNAME** with the specific model name

{% code overflow="wrap" %}
```
https://web.archive.org/cdx/search/cdx?url=downloads.linksys.com/downloads/firmware/*&filter=original:.*MODELNAME.*(bin|img)$&collapse=urlkey&output=text
```
{% endcode %}

{% code overflow="wrap" %}
```
https://web.archive.org/cdx/search/cdx?url=downloads.linksys.com/support/assets/firmware/*&filter=original:.*MODELNAME.*(bin|img)$&collapse=urlkey&output=text 
```
{% endcode %}

`.*` : To match any values

`(bin|img)$`: To match the `bin` or `img` file extension (at the end of the URL). Linksys firmware files commonly has these prefixes

`collapse=urlkey`: Tells the API to only show one entry per unique URL

`output=text`: formats the results as a simple, newline-separated plaintext table

#### 2.2 Forums

{% embed url="https://www.linksysinfo.org/index.php?forums/linksys-official-firmware.32/" %}

### 3. D-Link

#### 3.1 General for most models

* User manual

{% embed url="https://tsd.dlink.com.tw/" %}

* Firmware

{% code title="google dork" overflow="wrap" %}
```shellscript
intitle:"index of" dlink firmware 
intitle:"index of" dlink firmware  -site:ftp.dlink.ru # to exclude popular results and find lesser known ones

intitle:"index of" ("dlink" OR "d-link") firmware # to be more precise
```
{% endcode %}

{% embed url="https://ftp.dlink.ru/pub" %}

{% embed url="https://ftp.dlink.com.tr/pub" %}

{% embed url="https://legacyfiles.us.dlink.com/" %}

{% embed url="https://support.d-link.ru/pub/" %}

#### 3.2 Finding specific models

```
intitle:"index of" ("NAME-VARIATION1 OR NAME-VARIATION2) firmware

# eg. 
intitle:"index of" ("dir-815" OR "dir815") firmware
```

`("dir-815" OR "dir815")`: 2 patterns are given to the query since the name may be presented as either on the webpage

### 4. TP-Link

#### 4.1 Official download

{% embed url="https://www.tp-link.com/sg/support/download/" %}

Does not contain firmware for legacy models. Refer to the next few sections instead.

#### 4.2 General for most models

{% embed url="http://ftp.ufanet.ru/pub/firmware/Tp-Link/" %}

#### 4.3 Finding specific models

{% code title="google dork" %}
```
intitle:"index of" ("tplink" OR "tp-link") firmware ("MODELNAME1" OR "MODELNAME2")

# to be more precise
intitle:"index of" ("tplink" OR "tp-link") firmware ("MODELNAME1*zip" OR "MODELNAME2*zip")

# eg. 
intitle:"index of" ("tplink" OR "tp-link") firmware ("wdr4300" OR "wr743nd")
intitle:"index of" ("tplink" OR "tp-link") firmware ("wdr4300*zip" OR "wr743nd*zip")
```
{% endcode %}

The zip file extension is used since the firmware files provided by the official links were found to be a zip file

Many of the top results shows the open source non-official firmware(**Gluon**)

* **Gluon** is an open-source configuration framework built on top of **OpenWrt**

We can use the following query to filter the results:

{% code title="modified google dork to filter " %}
```
intitle:"index of" ("tplink" OR "tp-link") firmware ("wdr4300" OR "wr743nd") -gluon 
```
{% endcode %}

### 5. ASUS

### 6. Vivotek
