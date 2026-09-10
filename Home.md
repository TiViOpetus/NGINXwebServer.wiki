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

# Hakemistot ja asetukset

Oletushakemisto html-dokumenteille on `/var/www/html`. Hakemistoon voi siityä suoraan komennolla:
```shell
cd /var/www/html
```
Asennuksen mukaisen aloitussivun sisältöä voi muokata **nano**-editorilla:
```shell
nano index.nginx-debian.html
```
## Suomenkieliset sivustot
Kun tehdään sivuja suomeksi, pitää muista lisätä kieliasetus sivun otsaketietoihin:
```html
<!DOCTYPE html>
<html lang="fi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kielekkeen teksti</title>
</head>
<body>
    <p>Sivun varsinainen sisältö tulee tähän</p>
</body>
</html>
```
## Pääasetustiedosto

Asetuksiin liittyvät tiedostot löytyvät Linux-järjestelmistä yleensä `etc`-hakemistosta:
Todennäköisimmin käytössä oleva konfiguraatio on asennuksen jälkeen hakmistossa `/etc/nginx/sites-enabled` nimellä `default`.

Olennaisimmat asetukset kertovat, mistä hakemistosta www-sivujen aineistot löytyvät ja mikä on kotisivun nimi:
```shell
root /var/www/html;

	# Add index.php to the list if you are using PHP
	index index.html index.htm;

	server_name _;
```

Jos konfiguraatiota muokataan, NGINX-palvelin pitää käynnistää uudelleen tai vähintäänkin ladata konfiguraatiotiedostot uudelleen.

```shell
systemctl reload nginx
```
```shell
systemctl restart nginx
```
