# Nokia / Alcatel-Lucent ONT OperatorID Mapping

Mapping of every `OperatorID` found in `preconfiguration_decrypted.xml` (Nokia/Alcatel-Lucent GPON ONT preconfiguration) to a real operator, country and profile section.

> **Note:** The XML file does not name operators. The mapping was inferred from ACS/NTP hostnames, SSID patterns, support links and the structure of the ID codes, then cross-checked against public web sources where possible. It is **not** an official Nokia list. Verify *Medium* and *Unresolved* rows before relying on them.

## Summary

| Confidence | IDs | Meaning |
|---|---|---|
| High | 96 | Direct evidence in the file (ACS/NTP domain, SSID, support link, ProvisioningCode) and/or confirmed by a web source |
| Medium | 39 | Plausible from code structure plus indirect hints; no firm confirmation |
| Unresolved | 34 | No reliable mapping could be derived |
| **Total** | **169** | 167 operator-profile IDs plus `GENERIC` and `X000`; `HKBN` appears twice (inside the `XXXX` group and in its own section) |

**How the file is structured:** each top-level child of `<PreConfiguration>` is a profile section whose `n="..."` attribute holds one or more comma-separated OperatorIDs (e.g. `n="ALCL,ALCO,VNPT"`). All IDs in one section share the same settings.

## Full mapping

| OperatorID | Profile section | Operator | Country | Confidence | Evidence / notes | Web verification | ProvisioningCode | ACS URL |
|---|---|---|---|---|---|---|---|---|
| `GENERIC` | `GENERIC` | Global default settings (not an operator) | — | High | Generic WAN / ExecEnv settings | File evidence sufficient (not searched on the web) |  |  |
| `X000` | `X000` | Factory test profile (not an operator) | — | High | Only basic/ethport settings; repo: 'Factory test' | Verified: nokia-keygen repo |  |  |
| `TLXXMX` | `MXXT` | Telmex | Mexico | High | ProvisioningCode=TELMEX; ACS cwmp.telmex.com | Verified: nokia-keygen repo | `TELMEX` | `https://cwmp.telmex.com` |
| `MXXT` | `MXXT` | Telmex | Mexico | High | Same profile, TELMEX ACS | Verified: nokia-keygen repo | `TELMEX` | `https://cwmp.telmex.com` |
| `MXXTMX` | `MXXT` | Telmex | Mexico | High | Same profile, TELMEX ACS | Verified: nokia-keygen repo | `TELMEX` | `https://cwmp.telmex.com` |
| `PTXX` | `PTXX` | Telkom Indonesia (Speedy/IndiHome) | Indonesia | High | README: Indonesia / Speedy; ACS acs.telkom.net; SSID speedy@ | Verified: nokia-keygen repo |  | `http://acs-new.telkom.net:9090/web/tr069` |
| `PTXXID` | `PTXX` | Telkom Indonesia (Speedy/IndiHome) | Indonesia | High | Same profile; README: Speedy, Indonesia | Verified: nokia-keygen repo |  | `http://acs-new.telkom.net:9090/web/tr069` |
| `ALCL` | `ALCL` | Alcatel-Lucent / Nokia generic default | — | High | ProvisioningCode=ALCL; ACS acsgpon.alu.net; repo: 'generic HGU' (not an operator) | Verified: nokia-keygen repo | `ALCL` | `https://acsgpon.alu.net` |
| `ALCO` | `ALCL` | Generic HGU profile (same as ALCL) | — | Medium | Unlabeled alias under ALCL in the XML header; SLTM also uses ProvisioningCode=ALCO | Verified: nokia-keygen repo | `ALCL` | `https://acsgpon.alu.net` |
| `VNPT` | `ALCL` | VNPT (probable) | Vietnam | Medium | Unlabeled alias under ALCL (generic HGU) in the XML header; the VNQT profile has a VNPT SSID | Verified: nokia-keygen repo | `ALCL` | `https://acsgpon.alu.net` |
| `PHGL` | `PHGL` | Globe Telecom | Philippines | High | SSID GlobeAtHome; ACS gbbthd.com.ph | File evidence sufficient (not searched on the web) | `PHGL` | `http://gbbthd.com.ph:7547/ACS-server/ACS` |
| `LEBG` | `LEBG` | Unknown | Unknown | Unresolved | Uses ALCL defaults; no distinguishing hints | No corroborating web source found | `ALCL` | `https://acsgpon.alu.net` |
| `SRBJ` | `SRBJ` | Telekom Srbija (probable) | Serbia | Medium | Repo only says 'Serbia'; operator inferred from NTP ntp1.telekom.rs | Verified: nokia-keygen repo | `ALCL` | `http://10.2.2.2:7005/cwmpWeb/WGCPEMgt` |
| `ORGS` | `ORGS` | Generic profile (no operator specified) | Unknown | Unresolved | Repo README: 'Generic'; earlier 'Orange' guess dropped | Verified: nokia-keygen repo | `ALCL` | `https://acsgpon.alu.net` |
| `VFSP` | `VFSP` | Vodafone España | Spain | High | DNS vodafone.es; language spa-esp; ACS vf-acs.iservicesmail.com | Verified: nokia-keygen repo | `CNGF.DFLT` | `http://main.vf-acs.iservicesmail.com:8081/cwmpWeb/WGCPEMgt` |
| `XXXX` | `XXXX` | Generic SFU profile (not an operator) | — | High | Repo: 'generic SFU'; multi-ID minimal profile | Verified: nokia-keygen repo |  |  |
| `TKXX` | `XXXX` | Türk Telekom | Türkiye | High | Repo: 'Turkey Telcom SFU' (TR) | Verified: nokia-keygen repo |  |  |
| `TKXXTR` | `XXXX` | Türk Telekom | Türkiye | High | Repo: 'Turkey Telcom SFU' (TR) | Verified: nokia-keygen repo |  |  |
| `VZXX` | `XXXX` | Verizon | USA | High | Repo: 'Verizon USA SFU' | Verified: nokia-keygen repo |  |  |
| `VZXXUS` | `XXXX` | Verizon | USA | High | Repo: 'Verizon USA SFU' | Verified: nokia-keygen repo |  |  |
| `BCXX` | `XXXX` | Bell Canada | Canada | High | Repo: 'Bell Canada SFU' | Verified: nokia-keygen repo |  |  |
| `BCXXCA` | `XXXX` | Bell Canada | Canada | High | Repo: 'Bell Canada SFU' | Verified: nokia-keygen repo |  |  |
| `HKBN` | `XXXX` | Hong Kong Broadband Network | Hong Kong | High | ProvisioningCode=HKBN; also has its own section | File evidence sufficient (not searched on the web) |  |  |
| `HKXX` | `XXXX` | Hong Kong (operator unknown) | Hong Kong | Unresolved | Multi-ID minimal profile | No corroborating web source found |  |  |
| `SING` | `SING` | Singtel | Singapore | High | Repo: 'Singtel Singapore SFU' | Verified: nokia-keygen repo |  |  |
| `SINGSG` | `SING` | Singtel | Singapore | High | Repo: 'Singtel Singapore SFU' | Verified: nokia-keygen repo |  |  |
| `BTXX` | `BTXX` | BT Group (probable) | United Kingdom | Medium | BTGF profile uses a BT ACS; code is similar | No corroborating web source found |  |  |
| `TLKM` | `TLKM` | Telkom Indonesia (probable) | Indonesia | Medium | TLKM is Telkom Indonesia's stock ticker; no confirmation in the file | No corroborating web source found |  |  |
| `KSFU` | `KSFU` | Unknown | Unknown | Unresolved | No hints | No corroborating web source found |  |  |
| `CHTX` | `CHTX` | Chunghwa Telecom (probable) | Taiwan | Medium | Language=cht (Traditional Chinese) | No corroborating web source found |  |  |
| `HGXX` | `HGXX` | Hong Kong SFU profile (operator not specified) | Hong Kong | Medium | Repo: 'Hongkong SFU'; README says 'Generic' | Verified: nokia-keygen repo |  |  |
| `HGXXHK` | `HGXX` | Hong Kong SFU profile (operator not specified) | Hong Kong | Medium | Repo: 'Hongkong SFU'; no operator name | Verified: nokia-keygen repo |  |  |
| `ENTB` | `ENTB` | ETB | Colombia | High | ProvisioningCode=ETB; ACS acsgpon.etb.net.co | Verified: nokia-keygen repo | `ETB` | `https://acsgpon.etb.net.co` |
| `ENTBCO` | `ENTB` | ETB | Colombia | High | Same profile; CO suffix | Verified: nokia-keygen repo | `ETB` | `https://acsgpon.etb.net.co` |
| `AXTE` | `AXTE` | Axtel | Mexico | High | SSID Axtel-WiFi-Xtremo; domain gpon-axtel.alu.com | Verified: nokia-keygen repo |  |  |
| `AXTEMX` | `AXTE` | Axtel | Mexico | High | Same profile; MX suffix | Verified: nokia-keygen repo |  |  |
| `IUSA` | `IUSA` | Iusacell (AT&T Mexico) | Mexico | High | Domain gpon-iusacell.alu.com; NTP cronos.cenam.mx | Verified: nokia-keygen repo |  |  |
| `IUSAMX` | `IUSA` | Iusacell (AT&T Mexico) | Mexico | High | Same profile; MX suffix | Verified: nokia-keygen repo |  |  |
| `STXX` | `STXX` | stc (Saudi Telecom) | Saudi Arabia | High | ACS bootstrap.stc.com.sa; SSID STC_WiFi | Verified: nokia-keygen repo |  | `http://bootstrap.stc.com.sa/cwmpWeb/CPEMgt` |
| `STXXSA` | `STXX` | stc (Saudi Telecom) | Saudi Arabia | High | Same profile; SA suffix | Verified: nokia-keygen repo |  | `http://bootstrap.stc.com.sa/cwmpWeb/CPEMgt` |
| `DUXX` | `DUXX` | du (EITC) | UAE | High | Repo: 'The United Arab Emirates Du telecom HGU' | Verified: nokia-keygen repo |  | `http://172.21.138.20/cwmpWeb/WGCPEMgt` |
| `DUXXAE` | `DUXX` | du (EITC) | UAE | High | Repo: du telecom HGU; AE suffix | Verified: nokia-keygen repo |  | `http://172.21.138.20/cwmpWeb/WGCPEMgt` |
| `SAXX` | `DUXX` | Aliased with stc (Saudi Arabia) | Saudi Arabia | Medium | Repo lists it next to STXX, but in this file it sits in the DUXX section: conflicting | Verified: nokia-keygen repo |  | `http://172.21.138.20/cwmpWeb/WGCPEMgt` |
| `ITPC` | `ITPC` | ITPC (Iraqi Telecommunications & Post Co.) | Iraq | High | Repo: 'Iraq telecommunications company ITPC' | Verified: nokia-keygen repo |  | `http://172.21.138.20/cwmpWeb/WGCPEMgt` |
| `ITPCIQ` | `ITPC` | ITPC (Iraqi Telecommunications & Post Co.) | Iraq | High | Repo: ITPC; IQ suffix | Verified: nokia-keygen repo |  | `http://172.21.138.20/cwmpWeb/WGCPEMgt` |
| `KAZA` | `KAZA` | Kazakhtelecom | Kazakhstan | High | Repo: 'Kazakh Telecom Kazakhstan HGU' | Verified: nokia-keygen repo | `KAZA` |  |
| `KAZAKZ` | `KAZA` | Kazakhtelecom | Kazakhstan | High | Repo: Kazakhtelecom; KZ suffix | Verified: nokia-keygen repo | `KAZA` |  |
| `TKRG` | `TKRG` | Türk Telekom | Türkiye | High | Repo: 'Turkey Telcom HGU'; README: Turk Telecom | Verified: nokia-keygen repo |  |  |
| `TKRGTR` | `TKRG` | Türk Telekom | Türkiye | High | Repo: 'Turkey Telcom HGU'; README: Turk Telecom | Verified: nokia-keygen repo |  |  |
| `ITAX` | `ITAX` | WINDTRE (formerly Wind) | Italy | High | ACS acswind.wind.it | Verified: nokia-keygen repo | `ITAX` | `http://acswind.wind.it:8016/TR069` |
| `VIET` | `VIET` | Viettel | Vietnam | High | ACS viettelacs.vn; SSID VIETTEL- | Verified: nokia-keygen repo |  | `http://viettelacs.vn/gpon/alu/normal` |
| `ETIS` | `ETIS` | Etisalat (e&) | UAE | High | Repo: 'Etisalat UAE HGU'; ACS IP in Etisalat range | Verified: nokia-keygen repo | `ETIS` | `http://86.96.241.17:7547/ACS-server/ACS` |
| `ATEB` | `ATEB` | Atheeb Telecom (GO Telecom) | Saudi Arabia | High | XML: 'Saudi Arab Atheeb HGU'; README: GO Telecom, SSID GO_WiFi | Verified: nokia-keygen repo |  |  |
| `XDSL` | `XDSL` | Alcatel-Lucent generic DSL default | — | High | ACS acsdsl.alu.net (not an operator) | File evidence sufficient (not searched on the web) | `XDSL` | `https://acsdsl.alu.net` |
| `TRUE` | `TRUE` | True Internet (True Corp) | Thailand | High | README: True Internet, Thailand; ACS gpon.trueinternet.co.th | Verified: nokia-keygen repo |  | `http://gpon.trueinternet.co.th:9090/tr069` |
| `BTGF` | `BTGF` | BT (G.fast) | United Kingdom | High | ACS alu.gfast.bt.com | File evidence sufficient (not searched on the web) | `BTGF` | `https://alu.gfast.bt.com:7004/cwmpWeb/CPEMgt` |
| `GDSL` | `GDSL` | Alcatel-Lucent generic DSL (G.fast/DSL) | — | High | ACS acsdsl.alu.net (not an operator) | File evidence sufficient (not searched on the web) | `GDSL` | `https://acsdsl.alu.net` |
| `ATGF` | `ATGF` | Alcatel-Lucent generic DSL (G.fast) | — | Medium | ProvisioningCode=GDSL; acsdsl.alu.net | No corroborating web source found | `GDSL` | `https://acsdsl.alu.net` |
| `TEST` | `TEST` | Test profile (SIGH-based) | — | High | ProvisioningCode=SIGH; Singtel IMS domain names | File evidence sufficient (not searched on the web) | `SIGH` | `http://165.21.0.91/cwmpWeb/CPEMgt` |
| `SIGH` | `SIGH` | Singtel / SingNet | Singapore | High | Domain app.singnet.com.sg | Verified: nokia-keygen repo | `SIGH` | `https://bs-hdm.singnet.com.sg/cwmpWeb/CPEMgt` |
| `VFTK` | `VFTK` | Vodafone Türkiye | Türkiye | High | ACS acs.vodafone.net.tr; language tur | Verified: nokia-keygen repo | `VFTK` | `http://acs.vodafone.net.tr:930` |
| `MXXV` | `MXXV` | Telmex (Vendor reselling) | Mexico | High | Repo: 'Telmex as Vendor_reselling' | Verified: nokia-keygen repo | `TELMEX` | `https://cwmp.telmex.com` |
| `SAIB` | `SAIB` | Telmex (Unbundling) | Mexico | High | Repo: 'Telmex Unbundling'; ProvisioningCode=TELMEX | Verified: nokia-keygen repo | `TELMEX` | `https://cwmp.telmex.com` |
| `LATT` | `LATT` | Lattelecom (now Tet) | Latvia | High | Repo: 'Lattelekom' / 'lattecom' | Verified: nokia-keygen repo | `LATT` | `http://195.13.210.215:10301/acs/ ` |
| `JPNX` | `JPNX` | Unknown | Japan | Unresolved | ALCL-based; NTP ntp.ttn.ne.jp; language jap | Verified: nokia-keygen repo | `ALCL` | `https://acsgpon.alu.net` |
| `LAOS` | `LAOS` | Skytel | Laos | High | SSID SKYTEL-%4s | Verified: nokia-keygen repo | `LAOS` | `https://acsgpon.alu.net` |
| `VIVA` | `VIVA` | Vivacom | Bulgaria | High | SSID VIVACOM_FiberNet; ACS xnet-acs.contact.bg | Verified: nokia-keygen repo | `VIVA` | `https://xnet-acs.contact.bg` |
| `PXSF` | `PXSF` | Proximus (Belgacom) | Belgium | High | ACS acs.belgacom.be; NTP ntp.skynet.be | Verified: nokia-keygen repo | `PXSF` | `http://acs.belgacom.be` |
| `TLAR` | `TLAR` | Telecom Argentina | Argentina | High | ACS acs.tr069.telecom.com.ar | File evidence sufficient (not searched on the web) | `TLAR` | `http://acs.tr069.telecom.com.ar:8181/cwmp/pmpAcs` |
| `TLSF` | `TLSF` | TELUS | Canada | High | ACS acs.telus.com; Pacific time zone | File evidence sufficient (not searched on the web) | `TLSF` | `https://acs.telus.com:443` |
| `TIGO` | `TIGO` | Tigo (Millicom) | Unknown | Medium | Generic SSID/ACS; country unknown (Latin America) | No corroborating web source found | `TIGO` | `https://acsgpon.alu.net` |
| `OCIT` | `OCIT` | Orange Côte d'Ivoire | Côte d'Ivoire | High | ACS acs.orange.ci; SSID ORANGEFIBER | Verified: nokia-keygen repo | `OCIT` | `acs.orange.ci` |
| `EERG` | `EERG` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net; SSID NOKIA- | No corroborating web source found |  | `https://acs.nokia.net` |
| `TMUO` | `TMUO` | Telekom Malaysia (UniFi) | Malaysia | High | SSID NOKIA-n_%4s@UniFi | File evidence sufficient (not searched on the web) | `TMUO` | `http://192.168.5.100:9090/web/tr069` |
| `LTRW` | `LTRW` | Liquid Telecom | Rwanda | High | ACS axess.liquidtelecom.com/rwanda; PPP gpon.liquidtelecom.rw | File evidence sufficient (not searched on the web) | `LTRW` | `https://axess.liquidtelecom.com:7547/rwanda/CPEManager/CPEs/Auth_Basic/genericTR69` |
| `EPRG` | `EPRG` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net | No corroborating web source found | `EPRG` | `https://acs.nokia.net` |
| `EPRS` | `EPRS` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `EPRS` | `https://acs.nokia.net:7754` |
| `BRZL` | `BRZL` | Oi | Brazil | High | IPTV domain names *.iptv.oitv | File evidence sufficient (not searched on the web) | `BRZL` | `https://acs3p.oi.net.br:7548` |
| `JPNF` | `JPNF` | Unknown | Japan | Unresolved | Tokyo time zone; operator not identified | No corroborating web source found | `JPNF` |  |
| `JPNT` | `JPNF` | Unknown (NTT?) | Japan | Unresolved | Shares a profile with JPNF | No corroborating web source found | `JPNF` |  |
| `KDIF` | `KDIF` | KDDI (probable) | Japan | Medium | Code suggests KDDI Fiber; Tokyo time zone | No corroborating web source found | `KDIF` |  |
| `HGEN` | `HGEN` | Alcatel-Lucent generic DSL | — | Medium | ACS acsdsl.alu.net | No corroborating web source found | `HGEN` | `https://acsdsl.alu.net` |
| `TSAF` | `TSAF` | Openserve (Telkom SA) | South Africa | High | ACS tsm.tr69.osnet.co.za | File evidence sufficient (not searched on the web) | `TSAF` | `http://tsm.tr69.osnet.co.za:1111/ACS-INTF` |
| `BRTI` | `BRTI` | Bharti Airtel | India | High | ACS tms.airtelbroadband.in | File evidence sufficient (not searched on the web) | `BRTI` | `Http://tms.airtelbroadband.in:8103` |
| `VFXX` | `VFXX` | Vodafone (group / Spain ACS) | Spain (probable) | Medium | Same ACS as VFSP (vf-acs.iservicesmail.com); UTC+01:00 | No corroborating web source found | `ALCL` | `http://main.vf-acs.iservicesmail.com:8081/cwmpWeb/WGCPEMgt` |
| `EEEE` | `EEEE` | Unknown (Nokia default) | Unknown | Unresolved | No URL; UTC+08:00 | No corroborating web source found | `EEEE` |  |
| `EEAR` | `EEAR` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `EEAR` | `https://acs.nokia.net:7754` |
| `NKNA` | `NKNA` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `NKNA` | `https://acs.nokia.net:7754` |
| `VCSA` | `VCSA` | Vodacom | South Africa | High | ACS sbi-tr-069.vodacombusiness.co.za | File evidence sufficient (not searched on the web) | `VCSA` | `https://sbi-tr-069.vodacombusiness.co.za:7547/vodacom/CPEManager/CPEs/Auth_Basic/genericTR69` |
| `EEER` | `EEER` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `EEER` | `https://acs.nokia.net:7754` |
| `VFNB` | `VFNB` | Vodafone España (sub-profile) | Spain | Medium | Same ACS and language (spa-esp) as VFSP | No corroborating web source found | `CNGF.DFLT` | `http://main.vf-acs.iservicesmail.com:8081/cwmpWeb/WGCPEMgt` |
| `WLNP` | `WLNP` | WorldLink | Nepal | High | ACS acs.wlink.com.np | File evidence sufficient (not searched on the web) | `WLNP` | `https://acs.wlink.com.np` |
| `EENA` | `EENA` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net | No corroborating web source found |  | `https://acs.nokia.net` |
| `NKBB` | `NKBB` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `NKBB` | `https://acs.nokia.net:7754` |
| `MSNA` | `MSNA` | Unknown | Unknown | Unresolved | ALCL-based; no hints | No corroborating web source found | `MSNA` | `https://acsgpon.alu.net` |
| `NKBC` | `NKBC` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `NKBC` | `https://acs.nokia.net:7754` |
| `EPST` | `EPST` | Starman | Estonia | High | ACS acs.starman.ee | File evidence sufficient (not searched on the web) | `EPST` | `http://acs.starman.ee:8000/tr069` |
| `BTHA` | `BTHA` | Unknown | Thailand | Unresolved | NTP th.pool.ntp.org; UTC+07:00; operator unknown | No corroborating web source found | `BTHA` | `https://acs.ais.co.th:9090/web/tr069` |
| `TMTP` | `TMTP` | Telekom Malaysia | Malaysia | High | ACS acs.tm.com.my | File evidence sufficient (not searched on the web) | `TMTP` | `http://acs.tm.com.my:8082/tmacstr069` |
| `PSFU` | `PSFU` | Unknown | Unknown | Unresolved | Minimal profile | No corroborating web source found | `PSFU` |  |
| `BAIS` | `BAIS` | AIS (probable) | Thailand | Medium | Same Thailand NTP/settings as BTHA; code suggests AIS | No corroborating web source found | `BAIS` | `https://acs.ais.co.th:9090/web/tr069` |
| `XXPA` | `XXPA` | Nokia trial/PoC profile | — | Medium | ACS cdp11.trial.nokia.com | No corroborating web source found | `XXPA` | `https://cdp11.trial.nokia.com/cwmpWeb/CPEMgt` |
| `CHRA` | `CHRA` | Chorus | New Zealand | High | ACS acs.chorus.co.nz; SSID Chorus_ | File evidence sufficient (not searched on the web) | `CHRA` | `https://acs.chorus.co.nz:7013/cwmpWeb/CPEMgt` |
| `HKBN` | `HKBN` | Hong Kong Broadband Network | Hong Kong | High | ProvisioningCode=HKBN; also has its own section | File evidence sufficient (not searched on the web) | `HKBN` |  |
| `JPDX` | `JPDX` | Unknown | Japan | Unresolved | Internal-IP ACS; Tokyo time zone | No corroborating web source found | `JPDX` | `http://135.251.207.93:7013/cwmpWeb/CPEMgt` |
| `ARCL` | `ARCL` | Claro | Argentina | High | ACS acsfija.claro.com.ar | File evidence sufficient (not searched on the web) | `ARCL` | `http://acsfija.claro.com.ar:7547/tr069/ServiceHandle` |
| `PRCL` | `PRCL` | Claro | Puerto Rico | High | ACS acs.claropr.com | File evidence sufficient (not searched on the web) | `PRCL` | `https://acs.claropr.com` |
| `BCAF` | `BCAF` | Bell Canada | Canada | High | ACS cwmp.bcap.int.bell.ca | File evidence sufficient (not searched on the web) | `BCAF` | `https://cwmp.bcap.int.bell.ca` |
| `NBNF` | `NBNF` | NBN Co (probable) | Australia | Medium | UTC+10:00 Sydney; code reads NBN Fiber | No corroborating web source found | `NBNF` | `http://135.251.207.93:7013/cwmpWeb/CPEMgt` |
| `JPRF` | `JPRF` | Unknown | Japan | Unresolved | NTP ntp.ttn.ne.jp; Tokyo time zone | No corroborating web source found | `JPRF` | `http://135.251.207.93:7013/cwmpWeb/CPEMgt` |
| `SLTM` | `SLTM` | Sri Lanka Telecom | Sri Lanka | High | ACS acs.slt.lk | File evidence sufficient (not searched on the web) | `ALCO` | `http://acs.slt.lk` |
| `COCL` | `COCL` | Claro (probable) | Colombia | Medium | Code reads CO+CL; private-IP ACS | No corroborating web source found | `COCL` | `http://100.126.1.134:8080/ftacs-basic/ACS` |
| `ORFR` | `ORFR` | Orange France (probable) | France | Medium | Minimal profile; code suggests Orange France | No corroborating web source found |  |  |
| `CHRB` | `CHRB` | Chorus | New Zealand | High | ACS acs.rmp.chorus.nz | File evidence sufficient (not searched on the web) | `CHRB` | `https://acs.rmp.chorus.nz/cwmpWeb/WGCPEMgt` |
| `EGEA` | `EGEA` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `EGEA` | `https://acs.nokia.net:7754` |
| `EHOC` | `EHOC` | Hyperoptic | United Kingdom | High | ACS nokia-acs.hyper-optic.net; SSID Hyperoptic | File evidence sufficient (not searched on the web) | `EHOC` | `https://nokia-acs.hyper-optic.net/cwmpWeb/WGCPEMgt` |
| `GSHO` | `GSHO` | Hyperoptic | United Kingdom | High | ACS nokia-acs.hyperoptic.com | File evidence sufficient (not searched on the web) | `GSHO` | `https://nokia-acs.hyperoptic.com/cwmpWeb/CPEMgt` |
| `BIBT` | `BIBT` | Balifiber (Balitower) | Indonesia | High | ACS acs.balifiber.id; tenantId=balitower | File evidence sufficient (not searched on the web) | `BIBT` | `http://acs.balifiber.id:7547` |
| `EGDU` | `EGDU` | du (EITC) | UAE | Medium | Same ACS IP as DUXX; UTC+04:00 | No corroborating web source found |  | `http://172.21.138.20/cwmpWeb/WGCPEMgt` |
| `GMAT` | `GMAT` | Maroc Telecom | Morocco | High | SSID Fibre_MarocTelecom | File evidence sufficient (not searched on the web) | `ALCL` |  |
| `OFIT` | `OFIT` | Open Fiber | Italy | High | ACS diaof.openfiber | File evidence sufficient (not searched on the web) | `OFIT` | `https://diaof.openfiber` |
| `TLPY` | `TLPY` | Fibertel (Telecom Argentina group) | Argentina (may be Paraguay) | Medium | ACS acs.fibertel.com.ar; code PY may mean Paraguay | No corroborating web source found | `TLPY` | `http://acs.fibertel.com.ar:7005/cwmpWeb/CPEMgt` |
| `XXPC` | `XXPC` | China Mobile (CMCC), generic/template | China | Medium | CMCC references; fxltsbl.com CMEI | No corroborating web source found | `XXPC` |  |
| `EZPC` | `EZPC` | China Mobile (CMCC), Hubei (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `EZPC` |  |
| `GDPC` | `GDPC` | China Mobile (CMCC), Guangdong (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `GDPC` |  |
| `GXPC` | `GXPC` | China Mobile (CMCC), Guangxi (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `GXPC` |  |
| `GSPC` | `GSPC` | China Mobile (CMCC), Gansu (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `GSPC` |  |
| `HLPC` | `HLPC` | China Mobile (CMCC), Heilongjiang (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `HLPC` |  |
| `ENPC` | `ENPC` | China Mobile (CMCC), province unknown | China | Medium | CMCC; province abbreviation could not be resolved | No corroborating web source found | `ENPC` |  |
| `JXPC` | `JXPC` | China Mobile (CMCC), Jiangxi (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `JXPC` |  |
| `JLPC` | `JLPC` | China Mobile (CMCC), Jilin (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `JLPC` |  |
| `SHPC` | `SHPC` | China Mobile (CMCC), Shanghai (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `SHPC` |  |
| `YNPC` | `YNPC` | China Mobile (CMCC), Yunnan (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `YNPC` |  |
| `SCPC` | `SCPC` | China Mobile (CMCC), Sichuan (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `SCPC` |  |
| `AHPC` | `AHPC` | China Mobile (CMCC), Anhui (guess) | China | Medium | CMCC; province guessed from code abbreviation | No corroborating web source found | `AHPC` |  |
| `HNPC` | `HNPC` | China Mobile (CMCC), Hunan/Hainan (guess) | China | Medium | CMCC; province abbreviation ambiguous | No corroborating web source found | `HNPC` |  |
| `TRCL` | `TRCL` | Turkcell Superonline | Türkiye | High | ACS acs.superonline.net; NTP cpentp.superonline.net | File evidence sufficient (not searched on the web) | `ALCL` | `http://acs.superonline.net:8015/cwmpWeb/WGCPEMgt` |
| `IMSO` | `IMSO` | Unknown | Unknown | Unresolved | ALCL-based; no hints | No corroborating web source found | `IMSO` | `https://acsgpon.alu.net` |
| `SAKE` | `SAKE` | Safaricom | Kenya | High | ACS fixedacsprod.safaricom.co.ke | File evidence sufficient (not searched on the web) | `SAKE` | `https://fixedacsprod.safaricom.co.ke:8443/ftacs-basic/ACS` |
| `EGNZ` | `EGNZ` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `EGNZ` | `https://acs.nokia.net:7754` |
| `BWLN` | `BWLN` | WorldLink | Nepal | High | ACS acs.cpe.wlink.com.np | File evidence sufficient (not searched on the web) | `BWLN` | `https://acs.cpe.wlink.com.np` |
| `BNZL` | `BNZL` | Unknown (Nokia default ACS) | Unknown | Unresolved | ACS acs.nokia.net:7754 | No corroborating web source found | `BNZL` | `https://acs.nokia.net:7754` |
| `BMAG` | `BMAG` | Magenta Telekom | Austria | High | OperatorSupportLink magenta.at | File evidence sufficient (not searched on the web) | `BMAG` |  |
| `EGAM` | `EGAM` | Allo | Malaysia | High | ACS acs.allo.my; SSID Allo- | File evidence sufficient (not searched on the web) | `EGAM` | `http://acs.allo.my:5122/tr069allo` |
| `BSTO` | `BSTO` | Stofa | Denmark | High | OperatorSupportLink stofa.dk | File evidence sufficient (not searched on the web) | `BSTO` |  |
| `VFGP` | `VFGP` | Vodafone (probable) | Unknown | Medium | ACS acsgpon.alu.net; country unknown | No corroborating web source found | `VFGP` | `https://acsgpon.alu.net` |
| `PHRA` | `PHRA` | Unknown | Unknown | Unresolved | SSID RADIUS%5s; no hints | No corroborating web source found | `PHRA` |  |
| `DFNL` | `DFNL` | Delta Fiber Netwerk (DFN) | Netherlands | High | acs-nokia.dfn.nl; DFN = Delta Fiber Netwerk (KPN forum) | Verified: KPN community forum | `DFNL` | `https://acs-nokia.dfn.nl:7443/nokia-acs` |
| `MEGA` | `MEGA` | Megacable | Mexico | High | ACS acsvip.megared.net.mx; SSID Megacable- | File evidence sufficient (not searched on the web) | `MEGA` | `http://acsvip.megared.net.mx:7547/service/cwmp` |
| `BOLT` | `BOLT` | Bolt (probable) | Unknown | Unresolved | ALCL-based; ACS 162.245.51.40 | No corroborating web source found | `ALCL` | `http://162.245.51.40/cpe.php` |
| `BRDS` | `BRDS` | Unknown | Unknown | Unresolved | SSID RADIUS%5M; no hints | No corroborating web source found | `BRDS` |  |
| `BTUA` | `BTUA` | Unknown | Ukraine | Unresolved | NTP 0.ua.pool.ntp.org; SSID NOKIA- | No corroborating web source found | `BTUA` |  |
| `ANUY` | `ANUY` | Antel | Uruguay | High | ACS cpemgnt25.anteldata.com.uy; SSID Antel | File evidence sufficient (not searched on the web) | `ANUY` | `http://cpemgnt25.anteldata.com.uy:7005/cwmpWeb/CPEMgt` |
| `VNQT` | `VNQT` | VNPT | Vietnam | Medium | SSID VNPT-%4M | No corroborating web source found | `VNQT` | `http://10.149.247.147:8091` |
| `BTAM` | `BTAM` | Telecom Armenia (Team) | Armenia | High | ACS acs.telecomarmenia.am; SSID TEAM- | File evidence sufficient (not searched on the web) | `BTAM` | `http://acs.telecomarmenia.am:7547/` |
| `BSGS` | `BSGS` | Unknown | Singapore/Malaysia (probable) | Unresolved | Kuala Lumpur/Singapore time zone | No corroborating web source found | `BSGS` |  |
| `ZAIN` | `ZAIN` | Zain (probable) | Unknown | Medium | ProvisioningCode=ZAIN; country unknown | No corroborating web source found | `ZAIN` | `https://acs.nokia.net:7754` |
| `UNGP` | `UNGP` | Unknown | Unknown | Unresolved | ALHN SSID; no hints | No corroborating web source found | `UNGP` |  |
| `NLEC` | `NLEC` | Netlife | Ecuador | High | ACS acs.netlife.net.ec | File evidence sufficient (not searched on the web) | `NLEC` | `https://acs.netlife.net.ec:8443/tr069` |
| `BPPL` | `BPPL` | Play (P4) | Poland | High | ACS acs.ftth.play.pl | File evidence sufficient (not searched on the web) | `BPPL` | `https://acs.ftth.play.pl:10302/asc/` |
| `BOQA` | `BOQA` | Ooredoo (Qtel) | Qatar | High | ACS qtelacs.qatar.net.qa | File evidence sufficient (not searched on the web) | `BOQA` | `http://qtelacs.qatar.net.qa/cwmpWeb/CPEMgt` |
| `TLEG` | `TLEG` | Telecom Egypt (TE Data) | Egypt | High | ACS acs.tedata.net.eg | File evidence sufficient (not searched on the web) | `TLEG` | `http://acs.tedata.net.eg/` |
| `LSUK` | `LSUK` | Unknown (Nokia WiFi) | United Kingdom (probable) | Unresolved | NTP uk.pool.ntp.org; edge.apeu.wifi.nokia.com | No corroborating web source found | `LSUK` | `https://edge.apeu.wifi.nokia.com` |
| `BAGS` | `BAGS` | Salzburg AG | Austria | High | ACS cablelink.at; OperatorSupportLink salzburg-ag.at | File evidence sufficient (not searched on the web) | `BAGS` | `https://fu-mgmt-acs.tools.cablelink.at:8444/ftacs-basic/ACS` |
| `NVGR` | `NVGR` | Nova (Forthnet) | Greece | High | ACS acs.forthnet.gr | File evidence sufficient (not searched on the web) | `NVGR` | `http://acs.forthnet.gr:7547/` |
| `CABS` | `CABS` | Cable Bahamas (ALIVFibr) | Bahamas | High | NTP ntp.alivfibr.com; ALIVFibr is a Cable Bahamas product | Verified: alivfibr.com / cablebahamas.com | `CABS` | `https://acsgpon.alu.net` |
| `WHGR` | `WHGR` | Wind Hellas (Nova) | Greece | High | ACS tr069.tellas.gr; cid.ims.wind.gr | File evidence sufficient (not searched on the web) | `WHGR` | `http://tr069.tellas.gr:8084` |
| `BTEG` | `BTEG` | Unknown (Nokia default ACS) | Egypt (probable) | Unresolved | ACS acs.nokia.net:7754; EG suffix | No corroborating web source found | `BTEG` | `https://acs.nokia.net:7754` |
| `BTTE` | `BTTE` | Türk Telekom (TTNET) | Türkiye | High | ACS acs-tr069.ttnet.com.tr | File evidence sufficient (not searched on the web) | `BTTE` | `http://acs-tr069.ttnet.com.tr/cwmpWeb/WGCPEMgt` |

## Profiles shared by multiple IDs

| Profile section | IDs |
|---|---|
| `MXXT` | `TLXXMX`, `MXXT`, `MXXTMX` |
| `PTXX` | `PTXX`, `PTXXID` |
| `ALCL` | `ALCL`, `ALCO`, `VNPT` |
| `XXXX` | `XXXX`, `TKXX`, `TKXXTR`, `VZXX`, `VZXXUS`, `BCXX`, `BCXXCA`, `HKBN`, `HKXX` |
| `SING` | `SING`, `SINGSG` |
| `HGXX` | `HGXX`, `HGXXHK` |
| `ENTB` | `ENTB`, `ENTBCO` |
| `AXTE` | `AXTE`, `AXTEMX` |
| `IUSA` | `IUSA`, `IUSAMX` |
| `STXX` | `STXX`, `STXXSA` |
| `DUXX` | `DUXX`, `DUXXAE`, `SAXX` |
| `ITPC` | `ITPC`, `ITPCIQ` |
| `KAZA` | `KAZA`, `KAZAKZ` |
| `TKRG` | `TKRG`, `TKRGTR` |
| `JPNF` | `JPNF`, `JPNT` |

## Unresolved codes

| OperatorID | Section | Best guess | Country | Why unresolved |
|---|---|---|---|---|
| `LEBG` | `LEBG` | Unknown | Unknown | Uses ALCL defaults; no distinguishing hints |
| `ORGS` | `ORGS` | Generic profile (no operator specified) | Unknown | Repo README: 'Generic'; earlier 'Orange' guess dropped |
| `HKXX` | `XXXX` | Hong Kong (operator unknown) | Hong Kong | Multi-ID minimal profile |
| `KSFU` | `KSFU` | Unknown | Unknown | No hints |
| `JPNX` | `JPNX` | Unknown | Japan | ALCL-based; NTP ntp.ttn.ne.jp; language jap |
| `EERG` | `EERG` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net; SSID NOKIA- |
| `EPRG` | `EPRG` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net |
| `EPRS` | `EPRS` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `JPNF` | `JPNF` | Unknown | Japan | Tokyo time zone; operator not identified |
| `JPNT` | `JPNF` | Unknown (NTT?) | Japan | Shares a profile with JPNF |
| `EEEE` | `EEEE` | Unknown (Nokia default) | Unknown | No URL; UTC+08:00 |
| `EEAR` | `EEAR` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `NKNA` | `NKNA` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `EEER` | `EEER` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `EENA` | `EENA` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net |
| `NKBB` | `NKBB` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `MSNA` | `MSNA` | Unknown | Unknown | ALCL-based; no hints |
| `NKBC` | `NKBC` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `BTHA` | `BTHA` | Unknown | Thailand | NTP th.pool.ntp.org; UTC+07:00; operator unknown |
| `PSFU` | `PSFU` | Unknown | Unknown | Minimal profile |
| `JPDX` | `JPDX` | Unknown | Japan | Internal-IP ACS; Tokyo time zone |
| `JPRF` | `JPRF` | Unknown | Japan | NTP ntp.ttn.ne.jp; Tokyo time zone |
| `EGEA` | `EGEA` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `IMSO` | `IMSO` | Unknown | Unknown | ALCL-based; no hints |
| `EGNZ` | `EGNZ` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `BNZL` | `BNZL` | Unknown (Nokia default ACS) | Unknown | ACS acs.nokia.net:7754 |
| `PHRA` | `PHRA` | Unknown | Unknown | SSID RADIUS%5s; no hints |
| `BOLT` | `BOLT` | Bolt (probable) | Unknown | ALCL-based; ACS 162.245.51.40 |
| `BRDS` | `BRDS` | Unknown | Unknown | SSID RADIUS%5M; no hints |
| `BTUA` | `BTUA` | Unknown | Ukraine | NTP 0.ua.pool.ntp.org; SSID NOKIA- |
| `BSGS` | `BSGS` | Unknown | Singapore/Malaysia (probable) | Kuala Lumpur/Singapore time zone |
| `UNGP` | `UNGP` | Unknown | Unknown | ALHN SSID; no hints |
| `LSUK` | `LSUK` | Unknown (Nokia WiFi) | United Kingdom (probable) | NTP uk.pool.ntp.org; edge.apeu.wifi.nokia.com |
| `BTEG` | `BTEG` | Unknown (Nokia default ACS) | Egypt (probable) | ACS acs.nokia.net:7754; EG suffix |

## Sources

- `preconfiguration_decrypted.xml` (the analysed file): ACS/NTP hostnames, SSIDs, support links, time zones.
- nokia-keygen (community reverse-engineering project): [README](https://git.lsd.cat/RealEnder/nokia-keygen/src/branch/master/Readme.md) and the `OPID | CID | ISP` comment header of [`preconfiguration_global.xml`](https://git.lsd.cat/g/nokia-keygen/src/commit/e9242bfdb55b0d5035997fd85d4f51166afd61d1/xml/preconfiguration_global.xml). It covers only the first ~40 codes (up to `OCIT`).
- ALIVFibr / Cable Bahamas: <https://www.rev.bs/wp-content/uploads/2026/02/Cable-Bahamas-Decommissioning-Schedule.pdf> (resolves `CABS`).
- KPN community forum: <https://community.kpn.com/internet-9/nieuwe-hardware-bij-monteurs-xgs-pon-ont-595278?postid=1786856> (DFN = Delta Fiber Netwerk, resolves `DFNL`).

## Caveats

- *(probable)* / *(guess)* mark unconfirmed mappings, mostly code-based inferences. Chinese `*PC` profile province names are guessed from abbreviations; the CMCC (China Mobile) link itself is evidenced in the file.
- `GENERIC`, `X000`, `ALCL`, `XDSL`, `GDSL`, `ATGF`, `HGEN`, `XXXX` and `TEST` are generic, factory or test profiles, not real operators.
- `SAXX` is listed under `STXX` (stc) in the nokia-keygen header but sits in the `DUXX` section of this file; the conflict is unresolved.
- Numeric/URL values (ACS URLs, IPs) are copied from the file as-is; several are private or placeholder addresses.
