# Raspbian
For permanent storage the Raspberry Pi's use a microSD card. The easiest way to
install the OS is to reformat the microSD card with a FAT partition and copy the
New Out Of Box Software (NOOBS) zip file to the microSD. Some distributors of
Raspberry Pi kits pre-load the microSD with NOOBS.
## Headless Setup
We needed a "headless" configuration of the raspberry pi. This way we can use
the raspberry pi without monitor, keyboard, or mouse connected to it.
### Connecting to Wi-Fi
The default Wi-Fi driver in raspbian 10 buster often has a bug. I was unable to
connect to Wi-Fi until adding the following three lines to /etc/dhcpcd.conf:

<code>
interface wlan0<br />
env ifwireless=1<br />
env wpa_supplicant_driver=wext<br />
</code>

[source](https://superuser.com/questions/1434621/set-wpa-supplicant-default-driver-on-startup/1508096)

Once those lines are added you could either use the GUI and click the Wi-Fi icon
in the top right or configure your network in
/etc/wpa_supplicant/wpa_supplicant.conf.

For most Wi-Fi networks you'll need your wpa_supplicant.conf to look have an
entry like this:

<code>
network={
	ssid="network-name"<br />
	psk="password"<br />
	key_mgmt=WPA-PSK<br />
}<br />
</code>

For an enterprise network, you need additional parameters. This worked for NAU's
main network:

<code>
network={<br />
	ssid="NAU"<br />
	key_mgmt=WPA-EAP<br />
	pairwise=CCMP<br />
	group=CCMP<br />
	eap=PEAP<br />
	identity="username"<br />
	password=hash:<hex-string><br />
	phase2="auth=MSCHAPV2"<br />
}<br />
</code>

You need to execute the wpa_passphrase command to get the proper hex string for
wpa_supplicant. The hash will allow you to avoid having your NAU password
recorded somewhere in plain text.
### SSH and XRDP
By default the SSH service does not run on boot. You'll need to run this command
to enable it to auto-start on boot:

<code>
sudo systemctl ssh enable
</code>

You'll have to do this for XRDP too if you want remote desktop access. XRDP is
not one of the default packages, so run the following:

<code>
sudo apt-get install xrdp<br />
sudo systemctl xrdp enable<br />
</code>

Now you won't need a monitor, keyboard, or mouse wherever you have network
access. To add an additional network to wpa_supplicant.conf you can plug the
microSD into your computer and edit the file manually. You have full edit access
to the files on the microSD.

Another popular option for a remote desktop is VNC. But XRDP tends to perform
better and may offer better compatibility with windows clients.
## Spectrum Analysis Software
### hackrf tools
You'll need the hackrf, libhackrf-dev, and libhackrf0 aptitude packages to use
the HackRF One device. The hackrf package provides CLI tools and the other two
packages provide C/C++ libraries.

Once you have these packages installed run the hackrf_info command as a sanity
check. It'll give you an error if there is anything wrong with your HackRF One
device.
### liquid-dsp
This software has to be cloned from github and compiled manually. It generalizes
the usage of different SDR devices.

[Github Repo](https://github.com/jgaeddert/liquid-dsp)
### qspectrumanalyzer
Install this via pip:

<code>
pip3 install qspectrumanalyzer
</code>

This is a simple to use GUI that'll show you what the amplitude of all signals
over the spectrum range of the HackRF One. Here's [the
documentation](https://pypi.org/project/QSpectrumAnalyzer/) of the software.

![Screenshot from spectrum analyzer](analyzer_screenshot.png?raw=true
"Screenshot from spectrum analyzer")
## RSSI Measuring
### Example
This program, taken from [here](https://github.com/mackmgg/sdr-utils) will
estimate RSSI over a given frequency range.

Compile:
<code>
gCc -Wall -o hackrf_rssi hackrf_rssi.c -lm -lc -lliquid -lhackrf
</code>

Run:
<code>
./hackrf_rssi
</code>

Output:
<code>
pi@raspberrypi:~/sdr-utils $ ./hackrf_rssi -f 2500<br />
Current RSSI: -122.665802 dBm<br />
Current RSSI: -93.010483 dBm<br />
Current RSSI: -94.818237 dBm<br />
Current RSSI: -93.313049 dBm<br />
Current RSSI: -93.110321 dBm<br />
Current RSSI: -93.543549 dBm<br />
Current RSSI: -92.831261 dBm<br />
Current RSSI: -92.947250 dBm<br />
</code>

It'll constantly stream output until you kill it with Control-C or it times
out. You can set a time by using the -t option of the program.
