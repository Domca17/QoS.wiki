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
`yourname#show run
Building configuration...

Current configuration : 5108 bytes
!
! Last configuration change at 11:00:25 UTC Mon Dec 7 2015 by cisco
version 15.2
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname yourname
!
boot-start-marker
boot-end-marker
!
!
logging buffered 51200 warnings
!
no aaa new-model
!
ip cef
!
!
!
ip dhcp excluded-address 10.10.10.1
!         
ip dhcp pool ccp-pool
 import all
 network 10.10.10.0 255.255.255.248
 default-router 10.10.10.1 
 lease 0 2
!
!
!
ip domain name yourdomain.com
no ipv6 cef
multilink bundle-name authenticated
!
!
!
crypto pki trustpoint TP-self-signed-185116943
 enrollment selfsigned
 subject-name cn=IOS-Self-Signed-Certificate-185116943
 revocation-check none
 rsakeypair TP-self-signed-185116943
!
!
crypto pki certificate chain TP-self-signed-185116943
 certificate self-signed 01
  30820229 30820192 A0030201 02020101 300D0609 2A864886 F70D0101 05050030 
  30312E30 2C060355 04031325 494F532D 53656C66 2D536967 6E65642D 43657274 
  69666963 6174652D 31383531 31363934 33301E17 0D313430 33313930 30343434 
  375A170D 32303031 30313030 30303030 5A303031 2E302C06 03550403 1325494F 
  532D5365 6C662D53 69676E65 642D4365 72746966 69636174 652D3138 35313136 
  39343330 819F300D 06092A86 4886F70D 01010105 0003818D 00308189 02818100 
  8A584981 C1F51BD7 0020C298 F03FC81F 7575CA91 AB8A9A60 D82397EC 78B44572 
  73E65511 05DD3D68 157893F4 D9088533 C0D63877 12978699 BCCED00A 596B8C09 
  E93BF8E2 92964008 870323B7 C3F41D3B C2DF1847 337304D8 A5502F84 C15E62D0 
  F45CC234 BF4108DE 469ADBEA 41CABA5F 7218DFD6 F37E72FA 9F6E66FA B6C476BB 
  02030100 01A35330 51300F06 03551D13 0101FF04 05300301 01FF301F 0603551D 
  23041830 168014DF ED416DD6 D08AC9D9 9DF80C18 0C435F68 45A00830 1D060355 
  1D0E0416 0414DFED 416DD6D0 8AC9D99D F80C180C 435F6845 A008300D 06092A86 
  4886F70D 01010505 00038181 0001B08D 8A27EB08 6DA30AF3 1C42220C CE1D3421 
  471C7DCB 6F62C6E2 373A7762 3D23F01D A0A9BB10 884FFBFA E1657A14 99429E34 
  3E72D3FF 7FC1FDCA 5D6424D5 761D0FDA 9F1CB0CB 51696945 6D5231EE 76804D25 
  4595D8D8 D604CCA9 A529ACB1 DFD66F32 31DA007C 7F7C7F44 9F8B84EE 78F383B6 
  2FA3E824 146BA610 74E78F7B 9C
        quit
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
 description $ETH-LAN$$ETH-SW-LAUNCH$$INTF-INFO-GE 0/0$
 ip address 192.168.10.1 255.255.255.0
 duplex auto
 speed auto
!
interface GigabitEthernet0/1
 ip address 192.168.20.1 255.255.255.0
 shutdown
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
ip http server
ip http access-class 23
ip http authentication local
ip http secure-server
ip http timeout-policy idle 60 life 86400 requests 10000
!
!
access-list 23 permit 10.10.10.0 0.0.0.7
!
!
!
control-plane
!         
!
banner exec ^C
% Password expiration warning.
-----------------------------------------------------------------------
 
Cisco Configuration Professional (Cisco CP) is installed on this device 
and it provides the default username "cisco" for  one-time use. If you have 
already used the username "cisco" to login to the router and your IOS image 
supports the "one-time" user option, then this username has already expired. 
You will not be able to login to the router with this username after you exit 
this session.
 
It is strongly suggested that you create a new username with a privilege level 
of 15 using the following command.
 
username <myuser> privilege 15 secret 0 <mypassword>
 
Replace <myuser> and <mypassword> with the username and password you want to 
use.
 
-----------------------------------------------------------------------
^C
banner login ^C
-----------------------------------------------------------------------
Cisco Configuration Professional (Cisco CP) is installed on this device. 
This feature requires the one-time use of the username "cisco" with the 
password "cisco". These default credentials have a privilege level of 15.
 
YOU MUST USE CISCO CP or the CISCO IOS CLI TO CHANGE THESE  PUBLICLY-KNOWN 
CREDENTIALS

Here are the Cisco IOS commands.

username <myuser>  privilege 15 secret 0 <mypassword>
no username cisco

Replace <myuser> and <mypassword> with the username and password you want 
to use. 

IF YOU DO NOT CHANGE THE PUBLICLY-KNOWN CREDENTIALS, YOU WILL NOT BE ABLE 
TO LOG INTO THE DEVICE AGAIN AFTER YOU HAVE LOGGED OFF.
 
For more information about Cisco CP please follow the instructions in the 
QUICK START GUIDE for your router or go to http://www.cisco.com/go/ciscocp 
-----------------------------------------------------------------------
^C        
!
line con 0
 login local
line aux 0
line 2
 no activation-character
 no exec
 transport preferred none
 transport output pad telnet rlogin lapb-ta mop udptn v120 ssh
 stopbits 1
line vty 0 4
 access-class 23 in
 privilege level 15
 login local
 transport input telnet ssh
line vty 5 15
 access-class 23 in
 privilege level 15
 login local
 transport input telnet ssh
!
scheduler allocate 20000 1000
!         
end
`