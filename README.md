# nokia-g-2426g-a-root-research
## Türkçe versiyonuna geçmek için [buraya tıklayın.](README_TR.md)
This project focuses on reverse engineering the Nokia G-2426G-A GPON ONT HGW provided by Turkcell Superonline, with particular emphasis on ISP-imposed restrictions, privileged account authentication, firmware internals, and root shell access.

The findings are based on analysis of ISP-customized firmware and device configurations. Behavior may differ across firmware versions and operator configurations.

### DISCLAIMER: The project is solely for educational and security purposes. Do not use the root and shell scripts on devices that you do not own. You are responsible for bricked devices.

## Device Specifications:

### For 3FE 49241 BB version (reference variant that will be used in this guide)

SoC: Econet EN7528DU MIPS 1004Kc 900 MHz 2 cores, 4 threads\
RAM: 256MB DDR3 integrated in SoC\
NAND FLASH: 512MB Micron NQ464 MT29F4G01ABAFDWB SPI\
Wi-Fi chips: MT7905D and MT7975\
4x1 Gigabit Ethernet output\
1 USB 2.0 input\
GPON BoSA optic input\
WiFi 6 802.11ax AX1800 2.4GHz and 5GHz supported

#### In 7368 G-2426G-A Product guide, other variants exist as:

| Order Kit Code | Provision (EMA) Code | Flash Memory | Power Adapter / Type | Region / Certificate |
| :--- | :--- | :--- | :--- | :--- |
| `3FE 49220 AA` | `3FE 49241 AA` | 256 MB NAND | 12V, 2-pin US (`FUHUA UES24WU` / `RUIDE`) | North America (ANSI / UL-CB) |
| `3FE 49220 BA` | `3FE 49241 BA` | 256 MB NAND | 12V, 2-pin EU (`FUHUA UES24WV` / `RUIDE`) | Europe (CE) |
| `3FE 49220 BB` *(Custom)* | `3FE 49241 BB` | **512 MB NAND** | 12V, 2-pin EU (`FUHUA UES24WV` / `RUIDE`) | Europe (CE) |
| `3FE 49220 CA` | `3FE 49241 BA` | 256 MB NAND | 12V, 3-pin UK (`FUHUA UES24WB` / `RUIDE`) | United Kingdom (CE) |

> **Common Hardware Features For All Variants:** GPON (SC/APC), 4x Gigabit Ethernet (RJ-45), 2x POTS (RJ-11), Wi-Fi 6 (2x2), USB

### UART:

![UART Pin](docs/uartpin.jpg)

UART is located on here. It runs on 3.3v and baud rate of 115200.

[UART Log](docs/nokia_uart_log.txt)

Some 2022-23 productions have completely UART console locked. Tweezing the NAND'S 2. and 4. pin while booting sometimes unlocks console and input. It's locked behind an ECC-algorithym called Password2. Most likely uses a token from Nokia server to pass the challenge-response.

> Note: It is important to take a full dump before tweezing. Shorting wrong pins may permanently damage NAND and SoC.

### JTAG:

JTAG pins are on the Ethernet LEDs. More research is required to locate the specific pins.

### SPI NAND:

To dump the flash, the easy way is get a WSON8 POGO PIN adapter and use CH341A. CH341A must be modded to 3.3v. More info will be added later.

## Software Spesifications:

### Software versions known to exist:
```
3FE49226HJHK66 (2020)
3FE49226IJJI87 (around 2021)
3FE49226IJJJ09 (28 June 2022)
3FE49226IJJL04 (12 December 2022)
3FE49226IJKI11 (30 March 2023)
```

> **Note:** All firmwares use the same 3.18.21 kernel

On Superonline network, the firmware can be downloaded from ACS using this command:

```
curl.exe -v -H "User-Agent: DSL-Forum-TR-069" -H "Accept: */*" -o FE49226IJKI11 "http://acs.superonline.net:8010/firmware/FE49226IJKI11"
```

Firmware name must not contain the 3 number at first and extension like `.bin`

> Example file name: FE49226IJKI11

### OperatorID:

Nokia/Alcatel-Lucent uses a flag called OperatorID to customize features for ISP demands. Superonline uses TRCL.

[View complete OperatorID list](docs/operatorid.md)

### Learn PPPoE username and Password

The device sends /wan_list_app.cgi every time when the Nokia WiFi app is opened. It is possible to sniff the connection between these using Burp Suite. WAN list contains all information about saved WANs, such as username and password. The root script at below gets information from this page and display the user's own PPPoE username and password to use on a different router.

### Unlocking:

There are 3 ways to unlock.

#### With software:

#### 1. For TRCL/Superonline version 

Download [suser_apply_standalone.py](scripts/suser_apply_standalone.py)

Setup:

#### Windows

Install Python from official website

Open PowerShell and run below these in the same folder of the script

```
py -m venv .venv
.venv\Scripts\pip install requests cryptography pycryptodome
```
Run scripts
```
.venv\Scripts\python script.py
```
For example
```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD' `
  --check
```
Alternate:
```
.venv\Scripts\python suser_apply_standalone.py --host 192.168.1.1 --admin-user 'admin' --admin-password 'ROUTER_ADMIN_PASSWORD' --check
```
#### Linux / macOS

```
python3 -m venv .venv
.venv/bin/pip install requests cryptography pycryptodome
```
Run scripts:
```
.venv/bin/python script.py
```
For example
```
.venv/bin/python suser_apply_standalone.py \
  --host 192.168.1.1 \
  --admin-user 'admin' \
  --admin-password 'ROUTER_ADMIN_PASSWORD' \
  --check
```
Alternate:
```
.venv/bin/python suser_apply_standalone.py --host 192.168.1.1 --admin-user 'admin' --admin-password 'ROUTER_ADMIN_PASSWORD' --check
```

The commands below are provided for Windows PowerShell, but you can also use them on Linux/macOS as shown in the examples.

#### Check for the vulnerability

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD' `
  --check
```

Default IP for TRCL is `192.168.1.1`. You can learn the IP of your router with `ipconfig` on Windows and `ip route | grep default` on Linux/macOS. If admin user is other than `admin`, please enter it.

Output should like this:
```
[+] Web oturumu ve sayfa CSRF/AES bilgileri alindi.
[+] WAN / PPPoE kimlik bilgileri:
    Baglanti: 1_VOIP_TR069_INTERNET_R_VID_100
      Username: deneme1234567890@deneme
      Password: deneme123
[+] Zafiyet testi: HTTP 200, 3.9 saniye, yanit='{ "ret":"1" }'
[+] Zafiyet dogrulandi. Herhangi bir ayar degistirilmedi.
```
Otherwise:
```
[+] Web oturumu ve sayfa CSRF/AES bilgileri alindi.
[+] WAN / PPPoE kimlik bilgileri:
    Baglanti: 1_VOIP_TR069_INTERNET_R_VID_100
      Username: deneme1234567890@deneme
      Password: deneme123
[+] Zafiyet testi: HTTP 200, 3.9 saniye, yanit='{ "ret":"1" }'
[+] Beklenen gecikme yok; firmware uyumlu olmayabilir. Degisiklik yapilmadi.
```
Should work on JKI11 and below.

> The default password in TRCL for `admin` is `superonline`. However if you changed your password you must enter it. If you forgot you can factory reset with inserting pin into RESET hole for 15 seconds.

#### Enable sUser

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'superonline' `
  --new-suser-password 'Strong123!'
```

> Note: Password can only contain numbers, letters and special character ]!#+,-/@_:= \
Password should be at least 10 character\
Password should be at most 24 characters\
First character can not be special one\
Password must contain at least 1 alphabet, 1 number, and 1 special character\
The same character can not appear consecutively 8 times

#### Enable sUser with disable CWMP

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'superonline' `
  --new-suser-password 'Strong123!' `
  --disable-cwmp
```

> Disabling CWMP prevents your ISP from remote managing or upgrading your router's firmware.

#### Enable sUser with both disable CWMP and remove bridge mode lock (recommended)

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'superonline' `
  --new-suser-password 'Strong123!' `
  --disable-cwmp `
  --enable-wan-port-mapping
```

There is a bridge mode lock in TRCL that prevents bridging all the 4 LAN ports.

`<WanPortMappingDisable rw="RW" t="unsignedInt" v="4" dburi="InternetGatewayDevice.X_ASB_COM_PreConfig.X_ASB_COM_WanPortMappingDisable"/>`

This flag sets the `<WanPortMappingDisable` value `v="4"` to `v="0"`

#### How it works:

On TRCL, there are 2 users exist.

```
<AccountInfo. n="accountinfo" a="static">
<WebAccountUser t="string" ml="64" v="sUser" dburi="InternetGatewayDevice.X_Authentication.WebAccount.UserName"/>
<WebAccountPwd t="string" ml="64" v="" fri="genpwd_longpasswd" dburi="InternetGatewayDevice.X_Authentication.WebAccount.Password"/>
<WebAccountPresetPwd t="string" ml="64" v="" fri="genpwd_longpasswd" dburi="InternetGatewayDevice.X_Authentication.WebAccount.PresetPassword"/>
<AccountEnable t="string" v="true" dburi="InternetGatewayDevice.X_Authentication.Account.Enable"/>
<AccountUser t="string" ml="64" v="admin" dburi="InternetGatewayDevice.X_Authentication.Account.UserName"/>
<AccountPwd t="string" ml="64" v="superonline" dburi="InternetGatewayDevice.X_Authentication.Account.Password" WEBHotreset="true"/>
<AccountModifyPassword t="string" ml="64" v="NeedModify" dburi="InternetGatewayDevice.X_Authentication.Account.ModifyPassword"/>
</AccountInfo.>
```

The `admin` user cannot access backup/restore page, even with .cgi URL. `sUser` is locked behind a genpwd_longpasswd. To some resources it comes from WiFi password however in this case there is a different way. The genpwd_longpasswd comes from EXT_WEB_MGNT_PWD from the NAND's SECURITY partition written from factory which is encrypted with md5crypt. No known algorithms have been discovered nor an open password revealed.

`suser_apply_standalone.py` uses the WPS_newline exploit on the same local LAN router to open a UID 1100 shell and send commands. It sets the sUser's WebAccountPwd to a user's wanted one.

#### 2. Modifying the HEX values on a NAND dump

For 512 MB version, the OperatorID value is contained in: 

`0x06E400E0` \
`0x06E40338` \
`0x06E4085C` \
`0x06E800E0` \
`0x06E80338` \
`0x06E8085C` 

Change TRCL value to ALCL. 256 MB should be similar, but it can be learned using Claude. After changing and writing back the image you must factory reset to apply.

#### 3. Enabling sUser from image

Method coming soon.

#### Access hidden pages

On TRCL, even with sUser, some pages are hidden.

| Function | Page directory |
|---|---|
| Static routing | `/route.cgi` |
| Access control | `/access_control.cgi` |
| Backup/Restore | `/usb.cgi?backup` |
| Firmware upgrade | `/upgrade.cgi` |
| TR-069 / ACS | `/tr69.cgi` |

You can access them by login with sUser and directory URL to your ip

Example:
```
192.168.1.1/usb.cgi?backup
```

### Shell

To get a UID 1100 shell, download [router_command_standalone.py](scripts/router_command_standalone.py)

Same setup as `suser_apply_standalone.py`

Note that it is not a full root shell, `cfgcli` must be copied to `/tmp` to work, `ritool` works standalone perfectly fine.

#### Getting shell

It is recommended to use MobaXterm or similar terminal software to save outputs. Before changing anything always use `cfgcli dump` and `ritool dump`. Save outputs in case of something goes wrong.

```
.venv\Scripts\python router_command_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD'
```

#### If connection timeout happens

```
.venv\Scripts\python router_command_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD' `
  --port 4445
```

#### id

```
router> id
uid=1100(appService) gid=1100(appService) groups=1100(appService)
```

#### Use cfgcli

```
cp /sbin/cfgcli /tmp/cfgcli; /tmp/cfgcli -your command, for help -h; rm -f /tmp/cfgcli
```

#### cfgcli dump

```
cp /sbin/cfgcli /tmp/cfgcli; /tmp/cfgcli dump; rm -f /tmp/cfgcli
```

(may need to re-enter once if no output)

#### cfgcli get value

```
cp /sbin/cfgcli /tmp/cfgcli; /tmp/cfgcli -g InternetGatewayDevice.ManagementServer.EnableCWMP; rm -f /tmp/cfgcli
```

#### cfgcli set value

```
cp /sbin/cfgcli /tmp/cfgcli; /tmp/cfgcli -s InternetGatewayDevice.ManagementServer.EnableCWMP false; rm -f /tmp/cfgcli
```

#### ritool dump

```
router> ritool dump
the Format:01
the MfrID:ALCL
the Factorycode:02
the HardwareVersion:3FE49241BBAA
the ICS:01
the YPSerialNum:        XXXXXXXX
the CleiCode:0000000000
the Mnemonic:G-2426G-A
the ProgDate:211130
the MACAddress:XX:XX:XX:XX:XX:XX
the DeviceIDPref:0000
the SWImage:005e
the OnuMode:0003
the G984Serial:xxxxxxxx
the HWConfiguration:0000000000000000
the PartNumber:3FE49239AAAA
the OperatorID:TRCL
the SLID:00000000000000000000000000000000
the CountryID:tr
the GroupID:00000000
```

#### ritool get

```
ritool get OperatorID
```

#### Change serial number

```
ritool set OperatorID 0000
```
If the desired serial number is non-Nokia, you must also set MfrID to manufacturer's one. \
All letters must be uppercase for example ALCL
```
ritool set MfrID XXXX
```
For the remainder, all letters must be lowercase; for example: 1a2b3c4d
```
ritool set G984Serial xxxxxxxx
```
```
ritool set OperatorID TRCL
```
> Note: Tested with Nokia G-010G-R S/N and even router is O5 OLT did not send CREATE command. Should make more researches.

#### Make router generic

```
ritool set OperatorID ALCL
```
and then factory reset to apply

#### Relocking

```
ritool set OperatorID TRCL
```
and factory reset

#### Relocking on TRCL

Just factory reset

### Enabling Telnet

#### Before JKI11

After login with `sUser`, go to `/access_control.cgi` and allow Telnet for LAN, and from `/usb.cgi?backup` backup the config. Decrypt the config using [@rajkosto](https://github.com/rajkosto)'s [nokia-router-cfg-tool.py](https://gist.github.com/rajkosto/e2b2455d457cc2be82dbb5c85e22d708) by `python nokia-router-cfg-tool.py -u config.cfg`. Edit these sections in XML.

`
<TelnetSshAccount. n="TelnetSshAccount" t="staticObject">
<Enable rw="RW" t="boolean" v="True"></Enable>
<UserName ml="64" rw="RW" t="string" v="ONTUSER"></UserName>
<Password ml="64" rw="RW" t="string" v="YOUR_PASSWORD" ckn="key3"></Password>
</TelnetSshAccount.>
`
You can set `ONTUSER` password to anything you want.
> If password has ealgo="ab" you must remove it.

`
<LimitAccount_ONTUSER t="boolean" v="false"></LimitAccount_ONTUSER>
`

`
<X_ASB_COM_ONTLOCK t="boolean" v="false"></X_ASB_COM_ONTLOCK>
`

Repack with the output of the command and name config.cfg again and restore config.

Connect with 192.168.1.1 and port 2323. Login with ONTUSER and your own password.

#### UID

`
[root@AONT: ONTUSER]# id
uid=0(root) gid=0(root) groups=0(root),10(wheel)
`

#### On JKI11

There is a lock that blocks ONTUSER access from OperatorID's other than 0000 and 9999.

Edit the config like JKI11.

Open shell from `router_command_standalone.py`

`ritool set OperatorID 0000` and then restart

Telnet 192.168.1.1:2323

Login with ONTUSER

`ritool set OperatorID TRCL` (or ALCL)

#### UID

```bash
[root@AONT: ONTUSER]# id
uid=0(root) gid=0(root) groups=0(root),10(wheel)
```

Stays until restart

The permanent solution is setting the OperatorID to 0000 or 9999. However, RI partition stays unlocked and for security purposes it is recommended to be on TRCL or ALCL for daily use. Or you can downgrade the firmware below JKI11 to use ONTUSER on all OperatorID's.
> Note: On OperatorID 0000 and 9999, web account user is superadmin and password is unique to device. If you can't login to web UI, telnet 192.168.1.1:2323, login with ONTUSER and SUGAR2A041. Write ritool set OperatorID TRCL and factory reset with holding the RESET butoon for 15 seconds. I will research the password algorithm behind it.

#### Downgrading Firmware

Login with `sUser` and /upgrade.cgi and select your firmware that you've downloaded. After instaling your router will restart and run the old firmware.

## References & Legal Disclaimer

* **Hardware & Technical Reference:** Information regarding hardware specifications, pinouts, and default web GUI parameters is summarized from the *Nokia 7368 ISAM ONT G-2426G-A Product Guide* (Document ID: `3FE-XXXXX-AAAA-TCZZA`, Issue 1, September 2020).
* **FCC Filing:** Publicly available regulatory documents and internal/external photos can be accessed via the [FCC OET Authorization Search](https://fccid.io/2ADZRG2426GA).

> **Disclaimer:** Nokia is a registered trademark of Nokia Corporation. The original product guide is proprietary to Nokia; therefore, the PDF file is not hosted in this repository. All hardware specifications and trademarks belong to their respective owners. This repository is provided for educational and interoperability purposes only.

## License

* **Scripts & Code:** Licensed under the [MIT License](LICENSE).
* **Documentation & Media:** Licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [LICENSE-DOCS](LICENSE-DOCS) for details.
