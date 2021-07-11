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

**In CoreELEC**:

![ceconfig2](https://user-images.githubusercontent.com/49594656/125180096-b19e2f00-e1bb-11eb-9be8-454106230924.png)

Use the CoreELEC configuration addon to access the SSH settings.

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

Now that the factory code has been found, it is time to link the corresponding event_code has to be found in [input-event-codes.sh](https://github.com/CoreELEC/remotes/blob/0618fae7f42fe497adbcd73af1ab756a1b88ffa3/resources/Code/input-event-codes.h#L191).

## Putting it all together:

| IRMP_code | factory_code | key_code |event_code | key_function |
| :--: | :--: | :--: | :--: | :--: |
| 0xb24d`4040` | 0x40400001 | | |
| `0x`b2`4d`4040 |  | 0x4d | 116 | KEY_POWER |

Proceed for each key on the remote.

| IRPM_code | key_code | event_code | key_function |
| :--: | :--: | :--: | :--: |
| 0xb2`4d`4040 | 0x4d | 116 | KEY_POWER |
| 0xbc`43`4040 | 0x43 | 113 | KEY_MUTE |
| 0xe8`17`4040 | 0x17 | 114 | KEY_VOLUMEDOWN |
| 0xe7`18`4040 | 0x18 | 115 | KEY_VOLUMEUP |
| 0xf4`0b`4040 | 0x0b | 103 | KEY_UP |
| 0xf1`0e`4040 | 0x0e | 108 | KEY_DOWN |
| 0xef`10`4040 | 0x10 | 105 | KEY_LEFT |
| 0xee`11`4040 | 0x11 | 105 | KEY_RIGHT |
| 0xf2`0d`4040 | 0x0d | 97 | KEY_ENTER |
| 0xe5`1a`4040 | 0x1a | 102 | KEY_HOME |
| 0xba`45`4040 | 0x45 | 125 | KEY_MENU |
| 0xbd`42`4040 | 0x42 | 1 | KEY_BACK |
| 0xfe`01`4040 | 0x01 | 2 | KEY_1 |
| 0xfd`02`4040 | 0x02 | 3 | KEY_2 |
| 0xfc`03`4040 | 0x03 | 4 | KEY_3 |
| 0xfb`04`4040 | 0x04 | 5 | KEY_4 |
| 0xfa`05`4040 | 0x05 | 6 | KEY_5 |
| 0xf9`06`4040 | 0x06 | 7 | KEY_6 |
| 0xf8`07`4040 | 0x07 | 8 | KEY_7 |
| 0xf7`08`4040 | 0x08 | 9 | KEY_8 |
| 0xf6`09`4040 | 0x09 | 10 | KEY_9 |
| 0xff`00`4040 | 0x00 | 11 | KEY_0 |
| 0xb8`47`4040 | 0x47 | 119 | KEY_PLAYPAUSE # MOUSE |
| 0xf3`0c`4040 | 0x0c |  | KEY_BACKSPACE # <x] |

## Entering everything in remote.conf

```
# amlogic NEC remote * Tanix Factory Remote

factory_code    = 0x40400001
# preset values
work_mode       = 0
repeat_enable   = 1
repeat_delay    = 130
repeat_peroid   = 120
release_delay   = 20
debug_enable    = 1

fn_key_scancode    = 0x47
left_key_scancode  = 0x10
right_key_scancode = 0x11
up_key_scancode    = 0x0b
down_key_scancode  = 0x0e
ok_key_scancode    = 0x0d

mouse_begin
		0 0x10
		1 0x11
		2 0x0b
		3 0x0e
mouse_end

# end of preset values

key_begin

    0x4d 116 # KEY_POWER
    0x43 113 # KEY_MUTE

    0x17 114 # KEY_VOLUMEDOWN
    0x18 115 # KEY-VOLUMEUP

    0x0b 103 # KEY_UP
    0x0e 108 # KEY_DOWN
    0x10 105 # KEY_LEFT
    0x11 106 #KEY_RIGHT
    0x0d 97  #KEY_ENTER

    0x1a 102 # KEY_HOME
    0x45 125 # KEY_MENU
    0x42 1   # KEY_BACK

    0x01 2   # KEY_1 
    0x02 3   # KEY_2
    0x03 4   # KEY_3
    0x04 5   # KEY_4
    0x05 6   # KEY_5
    0x06 7   # KEY_6
    0x07 8   # KEY_7
    0x08 9   # KEY_8
    0x09 10  # KEY_9
    0x00 11  # KEY_0

    0x53 119 # KEY_MEDIA_PAUSE
    0x44 52  # KEY_O (SHOW MEDIA CODEC)

key_end

# repeat key codes

repeat_key_begin

    0x4d 116 # KEY_POWER
    0x43 113 # KEY_MUTE

    0x17 114 # KEY_VOLUMEDOWN
    0x18 115 # KEY-VOLUMEUP

    0x0b 103 # KEY_UP
    0x0e 108 # KEY_DOWN
    0x10 105 # KEY_LEFT
    0x11 106 #KEY_RIGHT
    0x0d 97  #KEY_ENTER

    0x1a 102 # KEY_HOME
    0x45 125 # KEY_MENU
    0x42 1   # KEY_BACK

    0x01 2   # KEY_1 
    0x02 3   # KEY_2
    0x03 4   # KEY_3
    0x04 5   # KEY_4
    0x05 6   # KEY_5
    0x06 7   # KEY_6
    0x07 8   # KEY_7
    0x08 9   # KEY_8
    0x09 10  # KEY_9
    0x00 11  # KEY_0

    0x53 119 # KEY_MEDIA_PAUSE
    0x44 52  # KEY_O (SHOW MEDIA CODEC)

repeat_key_end
```



 