## Szakdolgozat – végleges, leadott változat

**Cím:** Egy középiskola komplex informatikai infrastruktúrájának tervezése és szimulációja
**Szerző:** Kovács Kornél, mérnökinformatikus BSc
**Intézmény:** Nyíregyházi Egyetem, Matematika és Informatika Intézet
**Témavezető:** Dancs Sándor mesteroktató
**Leadás:** 2026. november

### A projektről
Egy középiskola teljes hálózati és szerverinfrastruktúrájának megtervezése és szimulációja Cisco Packet Tracerben, a szerverszolgáltatások megvalósítása VirtualBox VM szervereken (Windows Server, Debian).

### Főbb elemek
- Három hálózati szegmens: oktatási, irodai és könyvtári (VEZER_RT, Iroda_RT, Konyvtar_RT)
- VLAN-ok: 30 INFOTEREM, 40 TANARI, 50 TANTEREM, 80 ITMEMBERS
- EIGRP (AS 10) dinamikus útválasztás, HDLC soros kapcsolatok
- HSRP redundancia (VEZER_RT + VEZER_RT_Clone)
- Internetkapcsolat: NAT/PAT, GRE-alagút a távmunkához, ACL-alapú tűzfal (WAN_IN, HOME_OUT)
- Szerverek: Windows Server (Active Directory – iskola.local, WDS), Debian (Samba, SSH), Packet Tracerben FTP/TFTP/HTTP
