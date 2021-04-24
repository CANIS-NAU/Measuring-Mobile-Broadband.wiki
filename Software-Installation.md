In order to measure wireless signal performance with a [Raspberry Pi](https://www.raspberrypi.org/help/what-%20is-a-raspberry-pi/) and [HackRF One](https://greatscottgadgets.com/hackrf/one/), we need to ensure that the correct software is installed on the Pi.

# Raspbian
For permanent storage the Raspberry Pi's use a microSD card. The easiest way to
install the OS is to reformat the microSD card with a FAT partition and copy the
New Out Of Box Software (NOOBS) zip file to the microSD. Some distributors of
Raspberry Pi kits pre-load the microSD with NOOBS.

NOOBS is a GUI installer for the Raspbian OS and should be pretty straight forward to
navigate.

[NOOBS Installation Documentation](https://www.raspberrypi.org/documentation/installation/noobs.md)
## Headless Setup
We need a "headless" configuration of the Raspberry Pi. This means that
the Raspberry Pi can be used without monitor, keyboard, or mouse physically connected to it.
### Connecting to Wi-Fi
The default Wi-Fi driver in Raspbian 10 Buster often has a bug. I was unable to
connect to Wi-Fi until adding the following three lines to /etc/dhcpcd.conf:

	interface wlan0
	env ifwireless=1
	env wpa_supplicant_driver=wext

[Source for the solution to the bug mentioned above](https://superuser.com/questions/1434621/set-wpa-supplicant-default-driver-on-startup/1508096)

Once those lines are added you could either use the GUI and click the Wi-Fi icon
in the top right or configure your network in
/etc/wpa_supplicant/wpa_supplicant.conf.

For most Wi-Fi networks you'll need your wpa_supplicant.conf to look have an
entry like this:

	network={
		ssid="network-name"
		psk="password"
		key_mgmt=WPA-PSK
	}

For an enterprise network, you need additional parameters. This worked for NAU's
main network:

	network={
		ssid="NAU"
		key_mgmt=WPA-EAP
		pairwise=CCMP
		group=CCMP
		eap=PEAP
		identity="username"
		password=hash:<hex-string>
		phase2="auth=MSCHAPV2"
	}

To obtain the hash you need to run these commands:

	read -p "Enter NAU password: " -s MYPASS
	echo -n "$MYPASS" | iconv -t utf16le | openssl md4
	
In the output of the second command you'll find the 32 digit hex string
representing the md4 hash. The hash will allow you to avoid having your NAU
password recorded somewhere in plain text. If you don't care to use a hash,
you could also use your plaintext password.

### SSH and XRDP
By default the SSH service does not run on boot. You'll need to run this command
to enable it to auto-start on boot:

	sudo systemctl enable ssh

You'll have to do this for XRDP too if you want remote desktop access. XRDP is
not one of the default packages, so run the following:

	sudo apt-get install xrdp
	sudo systemctl enable xrdp

Now you won't need a monitor, keyboard, or mouse wherever you have network
access. To add an additional network to wpa_supplicant.conf you can plug the
microSD into your computer and edit the file manually. You have full edit access
to the files on the microSD.

Another popular option for a remote desktop is VNC. But XRDP tends to perform
better and may offer better compatibility with windows clients.

#### Discovering the local IP address of your Raspberry Pi
One bottleneck will often be finding the right local IP address of the Pi. When
you have a monitor+keyboard+mouse connected you can of course run ifconfig to
discover the local IP address. But if you do not have access to these I'd
suggest using nmap. You can use the nmap command to scan the local network and
get open ports. [What is Nmap and How to Use It](https://www.varonis.com/blog/nmap-commands/). In the configuration I've described here there should be only
two open ports.

	Nmap scan report for 10.18.92.84
	Host is up (0.0087s latency).
	Not shown: 998 closed ports
	PORT     STATE SERVICE
	22/tcp   open  ssh
	3389/tcp open  ms-wbt-server
	
	
Above is a snippet of output from running:

	nmap -T4 10.18.92.0/23
	
On my local network I only found one host with both ssh and ms-wbt-server
enabled. I then ssh'd into the Pi using:

	ssh pi@10.18.92.84

If you are on ipv4 the local IP prefix should be your own local IP address,
slash, however many significant bits there are in your netmask. Example:
255.255.254.0 would indicate 23 significant bits whereas 255.255.255.0 would
indicate 24 significant bits. You can get your netmask by running ifconfig. [What is ifconfig and How to Use It](https://www.geeksforgeeks.org/ifconfig-command-in-linux-with-examples/).

## Spectrum Analysis Software
### hackrf tools
You'll need the hackrf, libhackrf-dev, and libhackrf0 aptitude packages to use
the HackRF One device. The hackrf package provides CLI tools and the other two
packages provide C/C++ libraries.

	sudo apt-get install hackrf libhackrf-dev libhackrf0

Once you have these packages installed run the hackrf_info command as a sanity
check. It'll give you an error if there is anything wrong with your HackRF One
device.
### liquid-dsp
This software has to be cloned from github and compiled manually. liquid-dsp generalizes
the usage of different SDR devices. Follow the installation instructions from
the repository closely. It may be beneficial to know 
which directory you are cloning repositories in. 

[Github Repo for liquid-dsp](https://github.com/jgaeddert/liquid-dsp)
### qspectrumanalyzer
Install this via [pip](https://realpython.com/what-is-pip/):

	pip3 install qspectrumanalyzer

This is a simple to use GUI that'll show you what the amplitude of all signals
over the spectrum range of the HackRF One. Here's [The
Documentation](https://pypi.org/project/QSpectrumAnalyzer/) of the software.

![Screenshot from spectrum analyzer](analyzer_screenshot.png?raw=true
"Screenshot from spectrum analyzer")
## RSSI Measuring
### Example
This program, taken from [here](https://github.com/mackmgg/sdr-utils) will
estimate RSSI over a given frequency range.

Compile:

	gcc -Wall -o hackrf_rssi hackrf_rssi.c -lm -lc -lliquid -lhackrf

Run:

	./hackrf_rssi


Output:

	pi@raspberrypi:~/sdr-utils $ ./hackrf_rssi -f 2500
	Current RSSI: -122.665802 dBm
	Current RSSI: -93.010483 dBm
	Current RSSI: -94.818237 dBm
	Current RSSI: -93.313049 dBm
	Current RSSI: -93.110321 dBm
	Current RSSI: -93.543549 dBm
	Current RSSI: -92.831261 dBm
	Current RSSI: -92.947250 dBm

It'll constantly stream output until you kill it with Control-C or it times
out. You can set a time by using the -t option of the program.

You now have all the software needed to measure wireless signal performance with a Raspberry Pi and HackRF One.