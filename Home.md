# OSTicket-sovellus

_OSTicket on palvelupyyntöjen hallintaan tarkoitettu avoinmen lähdekoodin sovellus. Se asennetaan Linux-virtuaalikoneeseen._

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
![Nimi ja lokaatio](https://github.com/user-attachments/assets/4de5163c-322b-4cfb-80c0-7c54c600ab06)

Nimetään virtuaalikone (1), valitaan **Store the virtual machine in a different location (2)**, valitaan tallennuslokaatio (3), mennään next:llä eteenpäin (4).