# Asetustenjakelu

Nykyisissä TCP/IP verkoissa työasemat saavat asetuksensa DHCP-palvelimelta.

![DHCP-liikenne](https://github.com/JaakkoVuorela/TAdokumentaatio/blob/main/docs/pictures/DHCP%20liikenne.png)

## Asetusten haku ensimmäisen kerran

**DHCP Discovery** viesti lähetetään verkon kaikille koneille, koska DHCP-asiakkaan asetuksissa ei ole tietoa DHCP-palvelimen osotteista (MAC- tai IP-osoite). Kaikkien koneiden MAC-osoitteet on `FF-FF-FF-FF-FF-FF` ja IP-osoitteena on 255.255.255.255. Tällaisesta sanomasta käytetään termiä yleislevitysviesti (broadcast). Niitä voi käyttää vain omassa lähiverkossa. Viestin tarkoitus on saada vastaus DHCP-palvelimena toimivalta koneelta.

Palvelin vastaa **DHCP Offer**-viestillä, jonka sisältö on tarjous koneelle sopivista IP-asetuksista. Asiakas ei kuitenkaan saa vielä ottaa asetuksia käyttöön. Tarjouksessa on mukana asetusten käyttöaika (lease time).

Saatuaan tarjouksen DHCP-asiakas pyytää saada ottaa tarjouksen mukaiset asetukset käyttöön **DHCP Request**-viestillä. Palvelin vastaa tähän **DHCP Acknowledgment (DHCP ACK)**-viestillä, jolloin asetukset ovat lopulta käytettävissä. Palvelin voi myös estää niiden käytön lähettämällä **DHCP Not Acknowledged (DHCP NAK)** viestin.

## Asetusten uudistaminen
Kun kone saa ensimmäisen kerran itselleen asetukset, se yrittää uudistaa niitä, kun puolet asetusten voimassaoloajasta (lease time) on kulunut. Tämä tapahtuu lähettämällä **DHCP Request**-viesti uudelleen. Jos saadaan vastaukseksi **DHCP ACK**-viesti, samoja asetuksia voi käyttää edelleen. Jos viesti on **DHCP NAK**, osoitepyyntö aloitetaan alusta (Discovery - Offer - Request - ACK).

```
wiresharkista kopioitua tietoa
```
Edellisessä kaappauksessa nähdään, että kaksi eri DHCP-palvelinta on tehnyt tarjouksen (33 ja 36 rivit) ja 192.168.196.129:n tekemästä tarjouksesta on lähetetty tilausvahvistus (ACK rivillä 38).

Seuraavassaa tulosteessa näkyy koneelle tarjotut IP-asetukset:

```
lisää kopioitua tietoa wiresharkista
```