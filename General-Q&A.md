## Question:

When trying read IR key codes by executing the command `ir-keytable -t`, I receive a: `/sys/class/rc/: No such file or directory. No devices found` error.

## Troubleshooting steps:

1. **Test the IR remote with a mobile phone.**
   
   Turn on the mobile phone camera and point it at the remote sensor. Push a remote button. If the IR transmitter LED turns on when pressing a remote key, the remote is functional.

![IR Emitter Test](https://user-images.githubusercontent.com/49594656/124531508-45df4f00-ddd4-11eb-8237-a94d1686fabf.png)

2. Remove all instances of Meson_IR and AmRemote configuration files on /storage and /flash partition.

   To make /flash accessible run in ssh: `mount -o remount,rw /flash`

   OR

   remove SD/Emmc and use a PC.

3. Reboot / restart / startup the device once all configuration files have been removed.

4. ssh into device:

`ssh root@<ip_of_device>`

5. Stop kodi and eventlircd:

`systemctl stop kodi` <br />
`systemctl stop eventlircd` <br />

6. Try:

`ir-keytable -p NEC,RC-5,RC-6,JVC,SONY -t` <br />
`ir-keytable -u` (1) <br />
`ir-keytable -u -v` <br />

7. Another way is to "reset" the decoder status by removing these files:

`/flash/remote.disable` <br />
`/storage/.config/remote.disable`

8. Meson-ir also can be forced by touching (2):

`/flash/remote.force_meson_ir` <br />
`/storage/.config/remote.force_meson_ir`

  **NOTES**: 

(1) `ir-keytable -u` starts the `IRMP` decoder containing most of the known IR protocols. <br />
(2) this should make the presence of (a) remote configuration file(s) irrelevant.

_If there is still no output on the console when pushing buttons on the remote, it is likely the IR transmitter is incompatible or the receiver broken_.