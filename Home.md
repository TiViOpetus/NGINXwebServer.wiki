# Asentaminen
Esimerkeissä asennus tehdään **VMWare Workstation Pro**-virtuaalikoneeseen, johon on käyttöjärjestelmänä **Debian 13.6**. Asennuskomennot tehdään esimerkeissä `root`-tunnuksella.

Käyttöjärjestelmän asentamisen jälkeen siirrytään pääkäyttäjäksi komennolla `su`. Se pyytää pääkäyttäjän salasanan, jonka antamisen jälkeen voidaan antaa tarvittavat asennuskomennot.

1. Päivitetään asennuspakettiluettelo:
```shell
apt update
```
2. Asennetaan NGINX-palvelin **apt**-repositoriosta:
```shell
apt install nginx
```
3. Käynnistetään palvelin järjestelmädemonin avulla:
```shell
systemctl start nginx
```
4. Tarkistetaan, että palvelimen palvelu on oikeasti lähtenyt käyntiin:
```shell
systemctl status nginx
```
:bulb: `Systemctl`-komennosta poistutaan näppäinkomennolla `CTRL`+`C`.
