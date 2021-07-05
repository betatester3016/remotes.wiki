Question:  I'm trying read IR codes and when sending command `ir-keytable -t` I'm getting `/sys/class/rc/: No such file or directory No devices found`

Troubleshooting steps:

1. Remove all instances of Meson_IR and AmRemote configuration files on /storage and /flash partition.
   To make /flash accessible run in ssh:
`mount -o remount,rw /flash`
OR
remove SD/Emmc and use a PC.

2. Reboot / restart / startup the device once all configuration files have been removed.

3. ssh into device:
`ssh root@<ip_of_device>`

4. Stop kodi and eventlircd:
`systemctl stop kodi`
`systemctl stop eventlircd`

5. Try:
`ir-keytable -p NEC,RC-5,RC-6,JVC,SONY -t`
`ir-keytable -u`
`ir-keytable -u -v`

If there is still no output on console when pushing buttons on the remote, the IR transmitter/receiver is most likely incompatible or broken.

`ir-keytable -u` do start the `IRMP` decoder what have most of known IR protocols. so if you still do not get an signal something else is broken.

test the ir remote: with mobile phone check if there is the IR transmitting LED flashing when pressing keys at the remote.

also these files need to be removed to "reset" the decoder status:

`/flash/remote.disable`
`/storage/.config/remote.disable`

and/or the meson-ir can be forced by:

`/flash/remote.force_meson_ir`
`/storage/.config/remote.force_meson_ir`

so the remote config should be able to stay in config folders