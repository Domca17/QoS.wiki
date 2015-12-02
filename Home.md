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