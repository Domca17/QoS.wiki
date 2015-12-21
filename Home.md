# Závěrečný projekt QoS
Budeme se zabírat Qos v třech případech ruzných zařízení - **cisco, mikrotik a openwrt.**
**Co můžeme pomocí QoSu dělat?**
* omezit provoz - tedy nastavit maximální pásmo, které může být použito
* vyhradit provoz - nastavit minimální (a občas stejné maximální) pásmo, které může být použito
* prioritizovat provoz - upřednostnit nějaký provoz před ostatním, aby nedocházelo ke zpoždění
* třídit provoz - rozdělit provoz do kategorií podle řady parametrů
* spravedlivě rozdělit pásmo - přichází různý provoz a všechen má odejít jedním (pomalejším) portem, můžeme zařídit, aby jeden provoz neobsadil odchozí pásmo a ostatní nebyl pouze zahazován, ale aby se pásmo spravedlivě rozdělovalo

**Mikrotik:**
* K dispozici mám router od mikrotiku RB2011UiAS-2HnD-IN
* [info](http://www.slideshare.net/czhuhu/mikrotik-oszaklady-17001394)
* [youtube](www.youtube.com/watch?v=9TW5xCHrjeM)
* [postup](http://wiki.mikrotik.com/wiki/NetworkPro_on_Quality_of_Service)

**Openwrt:**
* [info](http://wiki.openwrt.org/doc/uci/qos)

**Cisco:**
* [cisco](http://www.samuraj-cz.com/clanek/cisco-qos-1-uvod-do-quality-of-service-a-diffserv/)

[dj](http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/qos/command/qos-cr-book/qos-n1.html#wp3814598431)
2.1.4.2
[rate](http://www.cisco.com/c/en/us/td/docs/ios/12_2/qos/command/reference/fqos_r/qrfcmd8.html#wp1037428)

## konfigurace
Router#sh run
Building configuration...

*Dec 21 07:55:44.263: %SYS-5-CONFIG_I: Configured from console by console
Current configuration : 1130 bytes
!
! Last configuration change at 07:55:44 UTC Mon Dec 21 2015
version 15.2
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname Router
!
boot-start-marker
boot-end-marker
!
!
!
no aaa new-model
!
ip cef
!
!
!
!
!         
!
no ipv6 cef
multilink bundle-name authenticated
!
!
!
!
license udi pid CISCO2901/K9 sn FCZ181291J9
!
!
!
!
!
!
!
!
interface Embedded-Service-Engine0/0
 no ip address
 shutdown
!
interface GigabitEthernet0/0
 ip address 192.168.11.1 255.255.255.0
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 ip address 192.168.12.1 255.255.255.0
 duplex auto
 speed auto
!
interface Serial0/0/0
 no ip address
 shutdown
 clock rate 2000000
!
interface Serial0/0/1
 no ip address
 shutdown
 clock rate 2000000
!
ip forward-protocol nd
!
no ip http server
no ip http secure-server
!
!         
!
!
!
control-plane
!
!
!
line con 0
line aux 0
line 2
 no activation-character
 no exec
 transport preferred none
 transport output pad telnet rlogin lapb-ta mop udptn v120 ssh
 stopbits 1
line vty 0 4
 login
 transport input all
!
scheduler allocate 20000 1000
!
end
