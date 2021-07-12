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
| 0xb8`47`4040 | 0x47 | 119 | KEY_PLAYPAUSE # (mouse) |
| 0xf3`0c`4040 | 0x0c | 24 | KEY_O # <x] (Player process info) |

## Entering the data in remote.conf

Write the remote.conf file with a Windows text editor with RAW support such as [vim for Windows](https://www.vim.org/download.php#pc).

![image](https://user-images.githubusercontent.com/49594656/125302785-e2808000-e2f1-11eb-9383-268a4f5ec147.png)

```
#
# *********************************************************************************************************
#       this file is configuration for each factory remote device
#
# 	work_mode	  0 :software mode  1 :hardware mode
#	repeat_enable	  0 :disable repeat 1 :enable repeat
#
#	factory_code      each device has it's unique factory code.
#			  pattern:custom_code(16bit)+index_code(16bit)
#			  examble: 0xff000001 = 0xff00(custom cod)  0001 (index)
#
#	release_delay	  unit:ms.release will report from kernel to user layer after this period of time
#			  from press or repeat triggered.
#
#	debug_enable      0 :debug disable  1 :debug disable
#
# SW MODE:
#
#	bit_count	  how many bits in each frame
#	tw_leader_act	  time window for leader active
#	tw_bit0		  time window for bit0 time.
#	tw_bit1		  time window for bit1 time
#	tw_repeat_leader  time window for repeat leader
#
# REG
#
#	reg_base_gen	  set value for PREG_IR_DEC_BASE_GEN
#	reg_control	  set value for PREG_IR_DEC_CONTROL
#	reg_leader_act	  set value for PREG_IR_DEC_LEADER_ACTIVE
#	reg_leader_idle	  set value for PREG_IR_DEC_LEADER_IDLE
#	reg_repeat_leader set value for PREG_IR_DEC_REPEAT_IDLE
#	reg_bit0_time	  set value for PREG_IR_DEC_BIT0_TIME
#
# *********************************************************************************************************
#
# amlogic NEC remote * Tanix Factory Remote for all TX devices
#

factory_code    = 0x40400001

work_mode       = 0
repeat_enable   = 1
repeat_delay    = 130
repeat_peroid   = 120
release_delay   = 20
debug_enable    = 1

fn_key_scancode    = 0x47     # MOUSE
left_key_scancode  = 0x10     # KEY_LEFT
right_key_scancode = 0x11     # KEY_RIGHT
up_key_scancode    = 0x0b     # KEY_UP
down_key_scancode  = 0x0e     # KEY_DOWN
ok_key_scancode    = 0x0d     # KEY_ENTER

mouse_begin
		0 0x10     # KEY_LEFT
		1 0x11     # KEY_RIGHT
		2 0x0b     # KEY_UP
		3 0x0e     # KEY_DOWN
mouse_end

key_begin

    0x4d 116 # KEY_POWER
    0x43 113 # KEY_MUTE

    0x17 114 # KEY_VOLUMEDOWN
    0x18 115 # KEY-VOLUMEUP

    0x0b 103 # KEY_UP
    0x0e 108 # KEY_DOWN
    0x10 105 # KEY_LEFT
    0x11 106 # KEY_RIGHT
    0x0d 97  # KEY_ENTER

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

#    KEY_MOUSE IS MAPPED IN fn_scancode
    0x0c 24  # KEY_O <X] (PLAYER PROCESS INFO)

key_end

repeat_key_begin

    0x4d 116 # KEY_POWER
    0x43 113 # KEY_MUTE

    0x17 114 # KEY_VOLUMEDOWN
    0x18 115 # KEY-VOLUMEUP

    0x0b 103 # KEY_UP
    0x0e 108 # KEY_DOWN
    0x10 105 # KEY_LEFT
    0x11 106 # KEY_RIGHT
    0x0d 97  # KEY_ENTER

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

#    KEY_MOUSE IS MAPPED IN fn_scancode
    0x0c 24  # KEY_O <X] (PLAYER PROCESS INFO)

repeat_key_end
```

 