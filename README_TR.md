# nokia-g-2426g-a-root-research
## To switch to English version [click here.](README.md)
Bu proje, Turkcell Superonline tarafından sağlanan Nokia G-2426G-A GPON ONT HGW'nin tersine mühendisliğine odaklanmaktadır; özellikle ISS tarafından uygulanan kısıtlamalar, ayrıcalıklı hesap kimlik doğrulaması, ürün yazılımı iç yapısı ve root shell erişimi üzerinde durulmaktadır.

Bulgular, ISS tarafından özelleştirilmiş ürün yazılımı ve cihaz yapılandırmalarının analizine dayanmaktadır. Davranış, ürün yazılımı sürümlerine ve operatör yapılandırmalarına göre farklılık gösterebilir.

### YASAL UYARI: Bu proje yalnızca eğitim ve güvenlik amaçlıdır. Sahip olmadığınız cihazlarda root ve shell komut dosyalarını kullanmayın. Cihazınızın bozulmasından siz sorumlusunuz.

## Cihaz Özellikleri:

### 3FE 49241 BB sürümü için (bu rehberde kullanılacak referans sürüm)

SoC: Econet EN7528DU MIPS 1004Kc 900 MHz 2 çekirdek, 4 izlek\
RAM: 256MB DDR3 SoC'nin içine entegre\
NAND FLASH: 512MB Micron NQ464 MT29F4G01ABAFDWB SPI\
Wi-Fi çipleri: MT7905D ve MT7975\
4x1 Gigabit Ethernet çıkışı\
1 USB 2.0 girişi\
GPON BoSA optic girişi\
WiFi 6 802.11ax AX1800 2.4GHz ve 5GHz destekli

#### 7368 G-2426G-A Ürün talimatında, var olan diğer sürümler:

| Sipariş Kiti Kodu | Provizyon (EMA) Kodu | Flash Bellek | Güç Adaptörü / Tipi | Bölge / Sertifika |
| :--- | :--- | :--- | :--- | :--- |
| `3FE 49220 AA` | `3FE 49241 AA` | 256 MB NAND | 12V, 2-pin US (`FUHUA UES24WU` / `RUIDE`) | Kuzey Amerika (ANSI / UL-CB) |
| `3FE 49220 BA` | `3FE 49241 BA` | 256 MB NAND | 12V, 2-pin EU (`FUHUA UES24WV` / `RUIDE`) | Avrupa (CE) |
| `3FE 49220 BB` *(Custom)* | `3FE 49241 BB` | **512 MB NAND** | 12V, 2-pin EU (`FUHUA UES24WV` / `RUIDE`) | Avrupa (CE) |
| `3FE 49220 CA` | `3FE 49241 BA` | 256 MB NAND | 12V, 3-pin UK (`FUHUA UES24WB` / `RUIDE`) | Birleşik Krallık (CE) |

> **Tüm sürümler için ortak özellikler:** GPON (SC/APC), 4x Gigabit Ethernet (RJ-45), 2x POTS (RJ-11), Wi-Fi 6 (2x2), USB

### UART:

![UART Pin](docs/uartpin.jpg)

UART burada bulunur. 3.3v ve 115200 baud rate ile çalışır.

[UART Log](docs/nokia_uart_log.txt)

Bazı 2022-23 üretimlerinin UART konsolları tamamen kilitlidir. Cihaz açılırken NAND'ın 2. ve 4. pinlerini cımbızla değdirince bazen konsol ve giriş açılıyor. Password2 adı verilen ECC algoritmasıyla kilitlidir. Muhtemelen sorgulama-yanıtı geçmek için Nokia sunucusundan alınan bir token kullanıyor.

> Not: Pinleri birbirine değdirmeden önce NAND yedeği almak çok önemlidir. Yanlış pinleri birbirine değdirmek NAND'a ve SoC'ye kalıcı olarak zarar verebilir.

### JTAG:

JTAG pinleri Ethernet LED'lerindedir. Kesin pinleri belirlemek için daha fazla araştırma gerekli.

### SPI NAND:

Flash çipin dökümünü almak için WSON8 POGO pin adaptörü almak ve CH341A kullanmak en kolay yoldur. CH341A'ya 3.3v modu yapılmalıdır. Daha fazla bilgi daha sonra eklenecektir.

## Yazılım Özellikleri:

### Var olduğu bilinen firmware sürümleri:
```
3FE49226HJHK66 (2020)
3FE49226IJJI87 (around 2021)
3FE49226IJJJ09 (28 June 2022)
3FE49226IJJL04 (12 December 2022)
3FE49226IJKI11 (30 March 2023)
```

> **Not:** Tüm firmware'ler aynı 3.18.21 çekirdeğini kullanır.

Superonline ağında firmware ACS'den bu komutla indirilebilir:

```
curl.exe -v -H "User-Agent: DSL-Forum-TR-069" -H "Accept: */*" -o FE49226IJKI11 "http://acs.superonline.net:8010/firmware/FE49226IJKI11"
```

Firmware ismi baştaki 3 numarasını ve `.bin` gibi uzantıları içermemelidir.

> Örnek dosya ismi: FE49226IJKI11

### OperatorID:

Nokia/Alcatel-Lucent OperatorID adında ISS isteklerine göre özelleştirmek için bir bayrak kullanır. Superonline TRCL kullanır.

[Tüm OperatorID listesini gör](docs/operatorid.md)

### PPPoE kullanıcı adı ve şifresini öğrenme:

Cihaz, Nokia WiFi uygulaması her açıldığında /wan_list_app.cgi adresine bir istek gönderir. Burp Suite kullanılarak bu bağlantıdaki veriler yakalanıp incelenebilir. WAN listesi; kullanıcı adı ve parola gibi, kayıtlı tüm WAN bağlantılarına dair bilgileri içerir. Aşağıda yer alan root scripti, bu sayfadan verileri alır ve kullanıcının kendi PPPoE kullanıcı adı ve parolasını görüntüleyerek, bunların farklı bir yönlendiricide (router) kullanılabilmesini sağlar.

### Kilitleri açma:

Kilitleri açmanın 3 yolu bulunur.

#### Yazılımla:

#### 1. TRCL/Superonline sürümü için 

[suser_apply_standalone.py](scripts/suser_apply_standalone.py) scriptini indirin.

Kurulum:

#### Windows

Python'ı resmi web sitesinden indirin

PowerShell'i açın ve scriptle aynı klasör içinde aşağıdakileri çalıştırın

```
py -m venv .venv
.venv\Scripts\pip install requests cryptography pycryptodome
```
Scriptleri çalıştırın
```
.venv\Scripts\python script.py
```
Örneğin
```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD' `
  --check
```
Alternatif olarak
```
.venv\Scripts\python suser_apply_standalone.py --host 192.168.1.1 --admin-user 'admin' --admin-password 'ROUTER_ADMIN_PASSWORD' --check
```
#### Linux / macOS

```
python3 -m venv .venv
.venv/bin/pip install requests cryptography pycryptodome
```
Scriptleri çalıştırın
```
.venv/bin/python script.py
```
Örneğin
```
.venv/bin/python suser_apply_standalone.py \
  --host 192.168.1.1 \
  --admin-user 'admin' \
  --admin-password 'ROUTER_ADMIN_PASSWORD' \
  --check
```
Alternatif olarak:
```
.venv/bin/python suser_apply_standalone.py --host 192.168.1.1 --admin-user 'admin' --admin-password 'ROUTER_ADMIN_PASSWORD' --check
```

Aşağıdaki komutlar Windows PowerShell için sunulmuştur; ancak bunları örneklerde gösterildiği gibi Linux/macOS üzerinde de kullanabilirsiniz.

#### Açığı kontrol edin

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD' `
  --check
```

TRCL için varsayılan IP adresi `192.168.1.1`'dir. Yönlendiricinizin (router) IP adresini, Windows'ta `ipconfig` komutunu, Linux/macOS'te ise `ip route | grep default` komutunu kullanarak öğrenebilirsiniz. Eğer yönetici kullanıcı adı `admin` dışında bir şeyse, lütfen ilgili kullanıcı adını girin.

Çıktı şöyle bir şey olmalıdır:
```
[+] Web oturumu ve sayfa CSRF/AES bilgileri alindi.
[+] WAN / PPPoE kimlik bilgileri:
    Baglanti: 1_VOIP_TR069_INTERNET_R_VID_100
      Username: deneme1234567890@deneme
      Password: deneme123
[+] Zafiyet testi: HTTP 200, 3.9 saniye, yanit='{ "ret":"1" }'
[+] Zafiyet dogrulandi. Herhangi bir ayar degistirilmedi.
```
Yoksa:
```
[+] Web oturumu ve sayfa CSRF/AES bilgileri alindi.
[+] WAN / PPPoE kimlik bilgileri:
    Baglanti: 1_VOIP_TR069_INTERNET_R_VID_100
      Username: deneme1234567890@deneme
      Password: deneme123
[+] Zafiyet testi: HTTP 200, 3.9 saniye, yanit='{ "ret":"1" }'
[+] Beklenen gecikme yok; firmware uyumlu olmayabilir. Degisiklik yapilmadi.
```
JKI11 ve altında çalışmalıdır.

> TRCL'de `admin` kullanıcısı için varsayılan parola `superonline` şeklindedir. Ancak parolanızı değiştirdiyseniz, belirlediğiniz yeni parolayı girmeniz gerekir. Parolanızı unuttuysanız, RESET deliğine bir iğne sokup 15 saniye boyunca basılı tutarak cihazı fabrika ayarlarına döndürebilirsiniz.

#### sUser'ı etkinleştirin

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'superonline' `
  --new-suser-password 'Strong123!'
```

> Not: Şifre yalnızca sayılar, harfler ve özel karakterler içerebilir ]!#+,-/@_:=
Password should be at least 10 characters
Şifre en fazla 24 karakter olabilir
İlk karakter özel karakter olamaz
Şifre en az 1 harf, 1 rakam ve 1 özel karakter içermelidir
Aynı karakter peşpeşe 8 kere girilemez

#### CWMP'yi kapatarak sUser'ı etkinleştirin

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'superonline' `
  --new-suser-password 'Strong123!' `
  --disable-cwmp
```

> CWMP'yi devre dışı bırakmak, ISS'nizin yönlendiricinizin yazılımını uzaktan yönetmesini veya güncellemesini engeller.

#### CWMP'yi devre dışı bırakarak ve köprü modu kilidini kaldırarak sUser'ı etkinleştirin. (önerilen)

```
.venv\Scripts\python suser_apply_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'superonline' `
  --new-suser-password 'Strong123!' `
  --disable-cwmp `
  --enable-wan-port-mapping
```

TRCL'de, 4 LAN portunun tamamının köprülenmesini engelleyen bir köprü modu kısıtlaması bulunmaktadır.

`<WanPortMappingDisable rw="RW" t="unsignedInt" v="4" dburi="InternetGatewayDevice.X_ASB_COM_PreConfig.X_ASB_COM_WanPortMappingDisable"/>`

Bu bayrak, `<WanPortMappingDisable` değerini `v="4"` iken `v="0"` olarak ayarlar.

#### Nasıl çalışır:

TRCL'de 2 tane kullanıcı bulunur.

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

`admin` kullanıcısı, .cgi uzantılı URL'ler üzerinden dahi yedekleme/geri yükleme sayfasına erişememektedir. `sUser` hesabı, `genpwd_longpasswd` mekanizmasıyla kilitlenmiştir. Bazı kaynaklarda bu parolanın WiFi şifresiyle aynı olduğu belirtilse de, bu özel durumda durum farklıdır. `genpwd_longpasswd`, NAND belleğindeki `SECURITY` bölümünde yer alan ve fabrika çıkışında yazılmış olan `EXT_WEB_MGNT_PWD` değerinden türetilmekte olup, `md5crypt` ile şifrelenmiştir. Şu ana kadar bilinen herhangi bir algoritma keşfedilmemiş veya şifreyi açığa çıkaracak bir yöntem bulunamamıştır.

`suser_apply_standalone.py`, aynı yerel ağ (LAN) üzerindeki yönlendiricide WPS_newline açığını kullanarak UID 1100 değerine sahip bir kabuk (shell) açar ve komutlar gönderir. Bu işlem, sUser kullanıcısının WebAccountPwd parolasını, kullanıcının dilediği bir parola ile değiştirir.

#### 2. NAND dökümündeki HEX değerlerini değiştirme

512 MB sürümde OperatorID değerleri aşağıdakilerde bulunur: 

`0x06E400E0` \
`0x06E40338` \
`0x06E4085C` \
`0x06E800E0` \
`0x06E80338` \
`0x06E8085C` 

TRCL değerini ALCL olarak değiştirin. 256 MB için de benzer bir durum geçerli olmalıdır, ancak bu konuda Claude'dan bilgi alabilirsiniz. Değişikliği yapıp imaj dosyasını geri yazdıktan sonra, ayarların geçerli olması için cihazı fabrika ayarlarına döndürmeniz gerekir.

#### 3. İmajdaki sUser kullanıcısını etkinleştirme

Yöntem yakında gelecek.

#### Gizli sayfalara erişme

TRCL'de, sUser kullanıldığında dahi bazı sayfalar gizlidir.

| İşlev | Sayfa dizini |
|---|---|
| Statik yönlendirme | `/route.cgi` |
| Erişim kontrolü | `/access_control.cgi` |
| Yedekle/Geri Yükle | `/usb.cgi?backup` |
| Aygıt Yazılımı Yükseltmesi | `/upgrade.cgi` |
| TR-069 / ACS | `/tr69.cgi` |

Bunlara, sUser ve dizin URL'si ile IP adresiniz üzerinden giriş yaparak erişebilirsiniz.

Örnek:
```
192.168.1.1/usb.cgi?backup
```

### Shell

UID 1100 shell almak için, [router_command_standalone.py](scripts/router_command_standalone.py)'yi indirin.

`suser_apply_standalone.py` ile aynı kurulum

Bunun tam bir root kabuğu olmadığını unutmayın; `cfgcli` aracının çalışabilmesi için `/tmp` dizinine kopyalanması gerekir; `ritool` ise hiçbir ek işleme gerek kalmadan, tek başına sorunsuz bir şekilde çalışır.

#### Shell alma

Çıktıları kaydetmek için MobaXterm veya benzeri bir terminal yazılımı kullanılması önerilir. Herhangi bir değişiklik yapmadan önce mutlaka `cfgcli dump` ve `ritool dump` komutlarını kullanın. Bir sorun çıkması ihtimaline karşı çıktıları kaydedin.

```
.venv\Scripts\python router_command_standalone.py `
  --host 192.168.1.1 `
  --admin-user 'admin' `
  --admin-password 'ROUTER_ADMIN_PASSWORD'
```

#### Bağlantı zamanaşımı olursa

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

#### cfgcli kullanımı

```
cp /sbin/cfgcli /tmp/cfgcli; /tmp/cfgcli -your command, for help -h; rm -f /tmp/cfgcli
```

#### cfgcli dump

```
cp /sbin/cfgcli /tmp/cfgcli; /tmp/cfgcli dump; rm -f /tmp/cfgcli
```

(çıktı yoksa bir kere daha girmek gerekebilir)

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

#### Seri numarasını değiştirme

```
ritool set OperatorID 0000
```
İstenen seri numarası Nokia'ya ait değilse, MfrID değerini de ilgili üreticiye göre ayarlamanız gerekir. \
Tüm harfler büyük olmalıdır; örneğin: ALCL
```
ritool set MfrID XXXX
```
Geri kalan için tüm harfler küçük olmalıdır; örneğin: 1a2b3c4d
```
ritool set G984Serial xxxxxxxx
```
```
ritool set OperatorID TRCL
```
> Not: Nokia G-010G-R seri numarası ile test edildi; yönlendirici O5 durumunda olmasına rağmen OLT, CREATE komutunu göndermedi. Daha fazla araştırma yapılması gerekiyor.

#### Yönlendiriciyi jenerik hale getirme

```
ritool set OperatorID ALCL
```
fabrika ayarlarına dönerek uygulayın

#### Geri kilitleme

```
ritool set OperatorID TRCL
```
fabrika ayarlarına dön

#### Relocking on TRCL

Yalnızca fabrika ayarlarına dön

### Telnet açma

#### JKI11 öncesi

`sUser` ile giriş yaptıktan sonra `/access_control.cgi` sayfasına gidin ve LAN için Telnet erişimine izin verin; ardından `/usb.cgi?backup` adresinden yapılandırma dosyasının (config) yedeğini alın. [@rajkosto](https://github.com/rajkosto) tarafından hazırlanan [nokia-router-cfg-tool.py](https://gist.github.com/rajkosto/e2b2455d457cc2be82dbb5c85e22d708) aracını kullanarak, `python nokia-router-cfg-tool.py -u config.cfg` komutuyla yapılandırma dosyasının şifresini çözün. XML içerisindeki ilgili bölümleri düzenleyin.

`
<TelnetSshAccount. n="TelnetSshAccount" t="staticObject">
<Enable rw="RW" t="boolean" v="True"></Enable>
<UserName ml="64" rw="RW" t="string" v="ONTUSER"></UserName>
<Password ml="64" rw="RW" t="string" v="YOUR_PASSWORD" ckn="key3"></Password>
</TelnetSshAccount.>
`
`ONTUSER` parolasını dilediğiniz herhangi bir değer olarak ayarlayabilirsiniz.
> Eğer parolada `ealgo="ab"` ifadesi bulunuyorsa, bunu kaldırmanız gerekir.

`
<LimitAccount_ONTUSER t="boolean" v="false"></LimitAccount_ONTUSER>
`

`
<X_ASB_COM_ONTLOCK t="boolean" v="false"></X_ASB_COM_ONTLOCK>
`

Komutun çıktısını kullanarak dosyayı yeniden paketleyin, adını tekrar config.cfg yapın ve yapılandırmayı geri yükleyin.

192.168.1.1 adresine ve 2323 numaralı bağlantı noktasına (port) bağlanın. ONTUSER kullanıcı adı ve kendi parolanızla giriş yapın.

#### UID

`
[root@AONT: ONTUSER]# id
uid=0(root) gid=0(root) groups=0(root),10(wheel)
`

#### JKI11 üzerinde

0000 ve 9999 dışındaki OperatorID değerlerinden ONTUSER erişimini engelleyen bir kilit mekanizması mevcuttur.

Yapılandırmayı (config) JKI11 örneğindeki gibi düzenleyin.

`router_command_standalone.py` üzerinden kabuk (shell) ekranını açın.

`ritool set OperatorID 0000` komutunu uygulayın ve ardından cihazı yeniden başlatın.

Telnet ile 192.168.1.1:2323 adresine bağlanın.

ONTUSER kullanıcı bilgileriyle giriş yapın.

`ritool set OperatorID TRCL` (veya ALCL) komutunu çalıştırın.

#### UID

```bash
[root@AONT: ONTUSER]# id
uid=0(root) gid=0(root) groups=0(root),10(wheel)
```

Yeniden başlatmaya kadar geçerlidir

Kalıcı çözüm, OperatorID değerini 0000 veya 9999 olarak ayarlamaktır. Ancak, bu durumda RI bölümü kilidi açık kalır; güvenlik gerekçesiyle, günlük kullanımda TRCL veya ALCL modunda tutulması önerilir. Alternatif olarak, tüm OperatorID değerlerinde ONTUSER kullanabilmek için aygıt yazılımını (firmware) JKI11 sürümünün altına düşürebilirsiniz.
> Not: 0000 ve 9999 OperatorID değerlerinde, web hesabı kullanıcısı "superadmin"dir ve parola cihaza özeldir. Web arayüzüne giriş yapamıyorsanız, 192.168.1.1:2323 adresine telnet ile bağlanın; "ONTUSER" kullanıcı adı ve "SUGAR2A041" parolasıyla giriş yapın. "ritool set OperatorID TRCL" komutunu girin ve ardından RESET düğmesini 15 saniye basılı tutarak cihazı fabrika ayarlarına döndürün. Bunun ardındaki parola algoritmasını araştıracağım.

#### Firmware sürümünü düşürme (Downgrade)

`sUser` kullanıcı adıyla giriş yapıp `/upgrade.cgi` sayfasına gidin ve indirdiğiniz firmware dosyasını seçin. Kurulum tamamlandıktan sonra cihazınız yeniden başlayacak ve eski aygıt yazılımı ile çalışacaktır.

## Referanslar ve Yasal Uyarı

* **Donanım ve Teknik Referans:** Donanım özellikleri, pin dizilimleri ve varsayılan web arayüzü (GUI) parametrelerine ilişkin bilgiler, *Nokia 7368 ISAM ONT G-2426G-A Ürün Kılavuzu* (Belge Kimliği: `3FE-XXXXX-AAAA-TCZZA`, Sürüm 1, Eylül 2020) temel alınarak özetlenmiştir.
* **FCC Dosyası:** Düzenleyici kurum belgelerine ve cihazın iç/dış fotoğraflarına [FCC OET Yetkilendirme Arama](https://fccid.io/2ADZRG2426GA) sayfası üzerinden ulaşılabilir.

> **Yasal Uyarı:** Nokia, Nokia Corporation'ın tescilli ticari markasıdır. Orijinal ürün kılavuzu Nokia'ya ait olup, telif hakları kapsamındadır; bu nedenle PDF dosyası bu depoda (repository) barındırılmamaktadır. Tüm donanım özellikleri ve ticari markalar ilgili sahiplerine aittir. Bu depo, yalnızca eğitim ve birlikte çalışabilirlik (interoperability) amaçlarıyla sunulmuştur.

## Lisans

* **Betikler ve Kod:** [MIT Lisansı](LICENSE) altında lisanslanmıştır.
* **Dokümantasyon ve Medya:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) lisansı altında lisanslanmıştır. Ayrıntılar için [LICENSE-DOCS](LICENSE-DOCS) dosyasına bakınız.
