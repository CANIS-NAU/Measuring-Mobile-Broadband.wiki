# Raspbian
For permanent storage the Raspberry Pi's use a microSD card. The easiest way to
install the OS is to reformat the microSD card with a FAT partition and copy the
New Out Of Box Software (NOOBS) zip file to the microSD. Some distributors of
Raspberry Pi kits pre-load the microSD with NOOBS.
## Headless Setup
We needed a "headless" configuration of the raspberry pi. This way we can use
the raspberry pi without monitor or keyboard connected to it.
### Connecting to Wi-Fi
The default Wi-Fi driver in raspbian 10 buster had a bug. We added these three
lines to /etc/hdcpcd.conf:

interface wlan0<br/>
env ifwireless=1<br/>
env wpa_supplicant_driver=wext<br/>

[source](https://superuser.com/questions/1434621/set-wpa-supplicant-default-driver-on-startup/1508096)

