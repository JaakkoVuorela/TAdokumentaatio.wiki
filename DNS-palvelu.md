# Nimipalvelut
Käyttäjää ajatellen on helpompaa, että koneilla ja verkoilla on nimet. Datasiirrossa tarvitaan kuitenkin osoite: Internetin sisällä IP-osoite ja koneen omassa lähiverkossa lisäksi MAC-osoite. Kun IP-osoite on saatu selville, koneen käyttämä MAC-osoite saadaan selville **ARP-kyselyn** avulla.

Tärkein nimipalveluista on Domain Name Services (DNS).

## DNS-palvelu
DNS-palvelu toimii kolmen eri tekniikan sekamuotona.

### Iteratiivinen kysely


![Iteratiivinen kysely](https://github.com/JaakkoVuorela/TAdokumentaatio/blob/main/docs/pictures/juuritaso2.png)

1. - 7. Kysytään kohteen IP-osoitetta nimen perusteella: `www.ibm.com. mikä on IP-osoite?`
2. Kysy juuresta, palautetaan juuripalvelinten IP-osoitteet (tallennettu palvelimen `root hint`-asetukseen)
4. Kysy .com-päätteistä vastaavalta nimipalvelimelta, palautetaan niiden IP-osoitelista
6. Kysy .ibm:n nimipalvelimilta, palautetaan lista ibm:n julkisista nimipalvelimista
8. Lopullinen vastaus: www.ibm.com + lista sen käyttämistä IP-osotteista

### Rekursiivinen kysely

![Rekursiivinen kysely ](https://github.com/JaakkoVuorela/TAdokumentaatio/blob/main/docs/pictures/rekursiivinen.png)
 