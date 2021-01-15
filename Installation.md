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
interface wlan0<br/>
env ifwireless=1<br/>
env wpa_supplicant_driver=wext<br/>
</code>

[source](https://superuser.com/questions/1434621/set-wpa-supplicant-default-driver-on-startup/1508096)

Once those lines are added you could either use the GUI and click the Wi-Fi icon
in the top right or configure your network in
/etc/wpa_supplicant/wpa_supplicant.conf.

For most Wi-Fi networks you'll need your wpa_supplicant.conf to look have an
entry like this:

<code>
network={
	ssid="network-name"<br/>
	psk="password"<br/>
	key_mgmt=WPA-PSK<br/>
}<br/>
</code>

For an enterprise network, you need additional parameters. This worked for NAU's
main network:

<code>
network={<br/>
	ssid="NAU"<br/>
	key_mgmt=WPA-EAP<br/>
	pairwise=CCMP<br/>
	group=CCMP<br/>
	eap=PEAP<br/>
	identity="username"<br/>
	password=hash:<hex-string><br/>
	phase2="auth=MSCHAPV2"<br/>
}<br/>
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
sudo apt-get install xrdp<br/>
sudo systemctl xrdp enable<br/>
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
