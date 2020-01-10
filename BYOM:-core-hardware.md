# Bluetooth DS3

http://www.pabr.org/sixlinux/sixlinux.en.html#

Prepare for battle:

```bluetoothctl``` - Utility for scanning and managing connections at CLI

```lsusb``` - List USB devices

```service bluetooth status``` - Status of bluetooth

```dmesg | grep -i bluetooth``` - list linux hardware message logs related to bluetooth

```ls -a /dev/input/``` - List mounted input devices, check for js0

```vi /var/log/syslog``` - View the Linux system log file

`jstest` utility for verifying joystick signals (Raw RAM IO map) [`apt install joystick`,  ```jstest /dev/input/js0```]

`hciconfig -a` List bluetooth dongles

`hcitool` Another scanning and command tool for bluetooth

`lsmod` What kernel modules are currently loaded

`systemctl status bluetooth.service` Show the bluetooth service

Linux Bluetooth HIDP

`sixpair.c.` Command-line utility searches USB buses for SIXAXIS controllers and tells them to connect to a new Bluetooth master. The SIXAXIS apparently does not support the standard Bluetooth pairing procedure; instead, pairing is done over USB, which is arguably simpler and more secure.

What we want to see:

```
user@laptop2 ~ $ bluetoothctl
[NEW] Controller 58:91:CF:1C:30:17 laptop2 [default]
[NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
```

# Steps

## On laptop

1. Connect controller
1. Run lsusb, shows controller
1. Run jstest on js0, works
1. Run bluetootctl;

  ```
  [NEW] Controller A0:C5:89:D7:60:53 batcave [default]
  [NEW] Device 04:98:F3:31:C0:F3 PLAYSTATION(R)3 Controller
  [NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
    ```

1. sixpair
```
    ➜  ~ sudo ./sixpair
    Current Bluetooth master: a0:c5:89:d7:60:53
    Setting master bd_addr to 5c:f3:70:87:a6:5f
```

Note

The ASUS dongle is A6:5F (tested by unplugging/plugging with bluetoothctl). Therefore, the controller should have master bd_addr correct.

BUT: running .sixpair again shows the same, when it should show:

```
Current Bluetooth master: 5c:f3:70:87:a6:5f
Setting master bd_addr to 5c:f3:70:87:a6:5f
```

To indicate the controller master setting is stored.

1. Disconnect controller
1. Run bluetootctl
1. Connect controller
1. Devices - NO ENTRY

### ******************

`sudo usermod -G bluetooth -a username`

Restart machine.

### ******************

Now, sixpair shows:

```
Current Bluetooth master: 5c:f3:70:87:a6:5f
Setting master bd_addr to 5c:f3:70:87:a6:5f
```

SUCCESS.

```➜  ~ bluetoothctl
[NEW] Controller A0:C5:89:D7:60:53 batcave #1 [default]
[NEW] Device 04:98:F3:31:C0:F3 PLAYSTATION(R)3 Controller
[NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
[NEW] Controller 5C:F3:70:87:A6:5F batcave
```

SUCCESS?

Why two controllers?





```

Jun 17 09:48:37 batcave kernel: [  816.300071] usb 1-4: new full-speed USB device number 14 using xhci_hcd
Jun 17 09:48:37 batcave kernel: [  816.445250] usb 1-4: New USB device found, idVendor=8087, idProduct=0a2b
Jun 17 09:48:37 batcave kernel: [  816.445253] usb 1-4: New USB device strings: Mfr=0, Product=0, SerialNumber=0
Jun 17 09:48:37 batcave kernel: [  816.447852] Bluetooth: hci0: Bootloader revision 0.0 build 26 week 38 2015
Jun 17 09:48:37 batcave kernel: [  816.448856] Bluetooth: hci0: Device revision is 16
Jun 17 09:48:37 batcave kernel: [  816.448858] Bluetooth: hci0: Secure boot is enabled
Jun 17 09:48:37 batcave kernel: [  816.448860] Bluetooth: hci0: OTP lock is enabled
Jun 17 09:48:37 batcave kernel: [  816.448861] Bluetooth: hci0: API lock is enabled
Jun 17 09:48:37 batcave kernel: [  816.448862] Bluetooth: hci0: Debug lock is disabled
Jun 17 09:48:37 batcave kernel: [  816.448864] Bluetooth: hci0: Minimum firmware build 1 week 10 2014
Jun 17 09:48:37 batcave kernel: [  816.453813] Bluetooth: hci0: Found device firmware: intel/ibt-12-16.sfi
Jun 17 09:48:39 batcave kernel: [  817.997328] Bluetooth: hci0: Waiting for firmware download to complete
Jun 17 09:48:39 batcave kernel: [  817.997805] Bluetooth: hci0: Firmware loaded in 1514757 usecs
Jun 17 09:48:39 batcave kernel: [  817.997923] Bluetooth: hci0: Waiting for device to boot
Jun 17 09:48:39 batcave kernel: [  818.009819] Bluetooth: hci0: Device booted in 11697 usecs
Jun 17 09:48:39 batcave kernel: [  818.010000] Bluetooth: hci0: Found Intel DDC parameters: intel/ibt-12-16.ddc
Jun 17 09:48:39 batcave kernel: [  818.011888] Bluetooth: hci0: Applying Intel DDC parameters completed


```







```

Jun 17 09:51:03 batcave kernel: [  962.559888] usb 1-2: new full-speed USB device number 16 using xhci_hcd
Jun 17 09:51:04 batcave kernel: [  962.708917] usb 1-2: New USB device found, idVendor=054c, idProduct=0268
Jun 17 09:51:04 batcave kernel: [  962.708922] usb 1-2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
Jun 17 09:51:04 batcave kernel: [  962.708925] usb 1-2: Product: PLAYSTATION(R)3 Controller
Jun 17 09:51:04 batcave kernel: [  962.708927] usb 1-2: Manufacturer: Sony
Jun 17 09:51:04 batcave kernel: [  962.812061] input: Sony PLAYSTATION(R)3 Controller as /devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/0003:054C:0268.000D/input/input33
Jun 17 09:51:04 batcave kernel: [  962.812249] sony 0003:054C:0268.000D: input,hiddev0,hidraw4: USB HID v1.11 Joystick [Sony PLAYSTATION(R)3 Controller] on usb-0000:00:14.0-2/input0
Jun 17 09:51:04 batcave mtp-probe: checking bus 1, device 16: "/sys/devices/pci0000:00/0000:00:14.0/usb1/1-2"
Jun 17 09:51:04 batcave mtp-probe: bus: 1, device: 16 was not an MTP device
Jun 17 09:51:04 batcave bluetoothd[1210]: sixaxis: compatible device connected: PLAYSTATION(R)3 Controller (054C:0268)
Jun 17 09:51:04 batcave systemd-udevd[6011]: Process '/usr/bin/jscal-restore /dev/input/js0' failed with exit code 1.
Jun 17 09:51:04 batcave upowerd[1869]: (upowerd:1869): UPower-Linux-WARNING **: treating change event as add on /sys/devices/pci0000:00/0000:00:14.0/usb1/1-2/1-2:1.0/0003:054C:0268.000D/power_supply/sony_controller_battery_fc:62:b9:3b:b3:b5

```




```

idVendor           0x054c Sony Corp.
idProduct          0x0268 Batoh Device / PlayStation 3 Controller


```


### ************


```
➜  ~ bluetoothctl
[NEW] Controller 5C:F3:70:87:A6:5F batcave [default]
[NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
```

Why??

```
➜  ~ bluetoothctl
[NEW] Controller 5C:F3:70:87:A6:5F batcave [default]
[NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
[bluetooth]# agent on
Agent registered
[bluetooth]# ls
Invalid command
[bluetooth]# devices
Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
[bluetooth]# trust FC:62:B9:3B:B3:B5
Changing FC:62:B9:3B:B3:B5 trust succeeded
[bluetooth]# default-agent
Default agent request successful
[bluetooth]# quit
Agent unregistered
[DEL] Controller 5C:F3:70:87:A6:5F batcave [default]
```

### ***************

Now trying on RPi.

```(dk) pi@pure:~$ sudo ./sixpair
No controller found on USB busses.
```
Plug in controller.

```

(dk) pi@pure:~$ sudo ./sixpair
Current Bluetooth master: b8:27:eb:97:fd:6f
Setting master bd_addr to 5c:f3:70:87:a6:5f

```

```
(dk) pi@pure:~$ sudo ./sixpair
Current Bluetooth master: b8:27:eb:97:fd:6f
Setting master bd_addr to 5c:f3:70:87:a6:5f
```


Reboot.

```
(dk) pi@pure:~$ sudo ./sixpair
Current Bluetooth master: 5c:f3:70:87:a6:5f
Setting master bd_addr to b8:27:eb:97:fd:6f
```

Not stored???

jstest. Works.

```
(dk) pi@pure:~$ sudo ./sixpair
Current Bluetooth master: b8:27:eb:97:fd:6f
Setting master bd_addr to b8:27:eb:97:fd:6f
```

Why did it change??? Where is the dongle???

Unplug dongle.

```
(dk) pi@pure:~$ bluetoothctl
[NEW] Controller B8:27:EB:97:FD:6F pure [default]
[NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
```
Is it now paired to the RPi BT???


```
(dk) pi@pure:~$ bluetoothctl
[NEW] Controller B8:27:EB:97:FD:6F pure [default]
[NEW] Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
[bluetooth]# agent on
Agent registered
[bluetooth]# devices
Device FC:62:B9:3B:B3:B5 PLAYSTATION(R)3 Controller
[bluetooth]# trust FC:62:B9:3B:B3:B5
[CHG] Device FC:62:B9:3B:B3:B5 Trusted: yes
Changing FC:62:B9:3B:B3:B5 trust succeeded
[bluetooth]# default-agent
Default agent request successful
[bluetooth]# quit
Agent unregistered
[DEL] Controller B8:27:EB:97:FD:6F pure [default]
```

Unplug ps3 controller.

Center button, works (1 LED).

```
(dk) pi@pure:~$ ls /dev/input/js0
/dev/input/js0
```

WHY DOES THIS WORK?
