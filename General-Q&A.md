Question:  I'm trying read IR codes and when sending command ir-keytable -t I'm getting /sys/class/rc/: No such file or directory No devices found

Troubleshooting steps:

1. Remove all instances of Meson_IR and AmRemote configuration files on /storage and /flash partition.
   To make /flash accessible run in ssh:
`mount -o remount,rw /flash `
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







Message wiki
















