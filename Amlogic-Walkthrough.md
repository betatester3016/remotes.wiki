## Abstract:

This step by step tutorial shows how to create a remote.conf for a Tanix Factory Remote from scatch by using a PC, SSH, and a LAN.

![image](https://user-images.githubusercontent.com/49594656/125179356-a0e9bb00-e1b3-11eb-9175-5e676c8b6d84.png)

## Requirements:

* [PC with MS Windows](https://www.microsoft.com/)
* [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* [Android TV Set Top Box](https://en.wikipedia.org/wiki/Android_TV)
* [Home Area Network](https://en.wikipedia.org/wiki/Home_network)
* [CoreELEC](https://coreelec.org/) booting from (μ)SD Card or USB Flash Drive

## Preparations

Boot CoreELEC and:

**In Kodi**:

Change [settings](https://kodi.wiki/view/Settings) level to Advanced

Goto

Settings/Media/[General](https://kodi.wiki/view/Settings/Media/General) and enable: 

 * Show hidden files and directories
 * Allow file renaming and deletion

**In** [**Kodi File Manager**](https://kodi.wiki/view/File_manager):

 * add storage

![image](https://user-images.githubusercontent.com/49594656/125179899-f8d6f080-e1b8-11eb-9ba2-e597a1bf9277.png)

**In CoreELEC**:

Goto 

Settings/CoreELEC/Services/SSH

* Enable SSH

![image](https://user-images.githubusercontent.com/49594656/125179820-c678c380-e1b7-11eb-9e16-7271299ac1bd.png)

| IMPORTANT|
| ---- |
| Ensure the MS Windows PC and Android Set-top Box are both hard wired to, and receiving their network settings automatically from, the [home router or modem](https://en.wikipedia.org/wiki/Wireless_router). |

## SSH into device

![putty1](https://user-images.githubusercontent.com/49594656/125178655-9677f300-e1ac-11eb-96cb-df89ff4d655f.png)

If a security waring shows:

![putty2](https://user-images.githubusercontent.com/49594656/125178794-aba15180-e1ad-11eb-9da8-bee3bea5691a.png)

![putty3](https://user-images.githubusercontent.com/49594656/125179556-c6c38f80-e1b4-11eb-9fa4-5d79831b2d4d.png)

In the terminal run:

> systemctl stop kodi <br /> systemctl stop eventlircd <br /> ir-keytable -u

```
##############################################
#                  CoreELEC                  #
#            https://coreelec.org            #
##############################################

CoreELEC (official): 19.2-Matrix_rc2 (Amlogic-ng.arm)
CoreELEC:~ # systemctl stop kodi
CoreELEC:~ # systemctl stop eventlircd
CoreELEC:~ # ir-keytable -u
Protocols changed to irmp
Waiting for IRMP decode event. Please, press CTRL-C to abort.
```

Now press the remote power button

![power2](https://user-images.githubusercontent.com/49594656/125179712-7ea56c80-e1b6-11eb-997d-0dc5caa943d2.png)

```
Received IRMP code: remotewakeup='0xb24d4040', decode_type='0x0', remotewakeupmask='0xffffffff'
Received IRMP code: remotewakeup='0xb24d4040', decode_type='0x0', remotewakeupmask='0xffffffff'
```

## Legend

Received IRMP code: remotewakeup='`0xb24d4040`', decode_type='0x0', remotewakeupmask='0xffffffff'

The code is structured as follows:

| 0x | AA | BB | CCCC |
| -- | -- | -- | ---- |
| 0x | be | 4d | 4040 |

On soc Amlogic only sections 0x, BB and CCCC are needed for remote.conf.

0xBB is the key_code send by keypress.

CCCC is the factory_code.

```
#	factory_code      each device has it's unique factory code.
#			  pattern: custom_code(16bit)+index_code(16bit)
#			  example: 0xff000001 = 0xff00(custom cod) _ 0001 (index)
```

## Putting it all together:

| IRMP_code | factory_code | key_code |
| -- | -- | ---- |
| 0xb24d`4040` | 0x40400001 | |
| `0x`b2`4d`4040 |  | 0x4d |
 