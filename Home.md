# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaan tarkoitettu avoimen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

# Hyper-V virtuaalikone
Palvelupyyntöjen hallintajärjestelmä asennetaan **Debian 12**-virtuaalikoneeseen. Hyper-V-koneen asetukset ilmenevät seuraavasta taulukosta:

| Asetus | Arvo
|---|---|
RAM | 4 GB
CPU/ydin | 3 kpl
Levytila | 20 GB
Verkkoliitäntä | NATSwitch
Secure Boot | Microsoft UEFI Certificate Authority
Kiintolevy | Helpdesk.vhdx
DVD-asema | `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`

## Miten luodaan virtuaalikone Hyper-V:ssä:

![Miten aloitetaan](https://github.com/user-attachments/assets/1ef96acb-2a0d-44e4-8ec0-1a253f163fc9)
Valitaan **New** ja **Virtual Machine**.
***

![Nimi ja lokaatio](https://github.com/user-attachments/assets/814c3cda-b7cf-418a-a63e-b48738945296)

1.Nimetään virtuaalikone (1)
2. Valitaan **Store the virtual machine in a different location (2)**.
3. Valitaan tallennuslokaatio, (3), <sub>*(tässä kannattaa luoda uusi kansio samalla nimellä kuin luotu kone)</sub>*.
4. Mennään next:llä eteenpäin (4).
***

![Generaatio](https://github.com/user-attachments/assets/043cdad0-ea78-411f-b70d-bc0396ccad9e)

Nykyaikaiset käyttöjärjestelmät kannattaa määritellä 2. sukupolven virtuaalikoneiksi (Generation 2).
***

![Muisti](https://github.com/user-attachments/assets/79fa7a54-10fd-44be-87f0-0f69a4f51a8e)

Määritellään tarvittavan keskusmuistin minimimäärä ja mahdollistetaan dynaamisnen muistin kasvatus. Tarkista aina asennettavan järjestelmän dokumentaatiosta minimivaatimukset tai suositukset.
***

![Verkko](https://github.com/user-attachments/assets/09302852-d32f-42ac-833f-96e0a3b4e8a3)

Valitaan tarkoitukseen soveltuva virtuaalikytkin.
`Bridged`-verkko mahdollistaa virtuaalikoneen kytkemisen suoraan todelliseen lähiverkkoon. Virtuaalikoneellle on silloin annettava oikeassa verkossa toimivat IP-asetukset.
`NatSwitch` mahdollistaa sen, että virtuaalikoneelle on jokin muu kuin oikean verkon IP-osoite. Kun kone liikennöi Internettiin, sen IP-osoitteen tilalle annetaan oikean koneen IP-osoite. `Default Switch`-asetusta voi kokeilla, mikäli `NatSwitch`-asetuksella ei saa yhteyttä.
***

![Eri kiintolevyjen vaihtoehdot](https://github.com/user-attachments/assets/d26c9856-52c5-47c6-9751-7850caa0313f)

Virtuaalikoneelle määritellään kiintolevy, tälle on eri mahdollisuuksia:
1. Voidaan luoda samalla kuin virtuaalikone (1).
2. Virtuaalikone voi käyttää aiemmin luotua levyä (2).
3. Se voidaan luoda myöhemmin (3).
> :warning: Oletuksena kiintolevyn koko on 127 GB, levyn koko OSTicket:lle voi olla esim. 20 GB.
***

![Asennusmedia](https://github.com/user-attachments/assets/357a7389-8030-496b-9283-5f59aad52db4)

Lopuksi määritellään, mistä virtuaalikoneen käyttöjärjestelmän asennusmedia löytyy.
1. Usein on järkevää valita myöhemmin tapahtuva asennus (1).
2. Asennuksen voi myös tehdä oikealta DVD-asemalta tai ISO-tiedostosta (2).
3. Levykkeeltä (3).
4. Verkon asennuspalvelimelta (4).
***

Hyper-V:n oma dokumentaatio asennuksesta:
```
Name: helpdesk.testi
Generation: Generation 2
Memory: 4096 MB
Network: NatSwitch
Hard Disk: D:\Hyper-V\helpdesk.testi\helpdesk.testi\Virtual Hard Disks\helpdesk.testi.vhdx (VHDX, dynamically expanding)
Operating System: Will be installed at a later time
```

## Asetusten korjaaminen

![Asetukset](https://github.com/user-attachments/assets/a2635b51-067b-4ff2-864b-867de116d99e)

Mennään tekemään asetuksiin muutamia muutoksia. Halutun virtuaalikoneen pitää olla valittuna, jotta sen asetuksia pääsee muuttamaan.
***

![Boottaus](https://github.com/user-attachments/assets/683ba6e3-4d91-4119-98e8-497f85dc669b)

Muutetaan virtuaalikoneen boottaus-tapa **Microsoft UEFI Certificate Auhtority**:n
***

![Prosessorit](https://github.com/user-attachments/assets/28104900-1f5b-4788-8d60-e406a2679d1e)

Laitetaan prosessorien määräksi 3.
***

![Lisätään DVD](https://github.com/user-attachments/assets/debf74cf-32ec-4439-87d1-16c178b29c3a)

Lisätään DVD **Add Hardware** valikosta. Sieltä valitaan **SCSI Controller** ja painetaan **Add**.

![DVD](https://github.com/user-attachments/assets/f959afd4-0546-4d0a-9fa6-75b32211108d)

Valitaan **DVD Drive** ja painetaan **Add**

![Imagefile](https://github.com/user-attachments/assets/90dcc8fc-58a6-44f3-9235-88e01223a9f9)

Lisätään haluttu Image file, joka löytyy **Browse**-nappia painamalla polusta: `M:\lnx\Debian\debian-12.7.0-amd64-netinst.iso`
Tämän jälkeen voi painaa OK
***
