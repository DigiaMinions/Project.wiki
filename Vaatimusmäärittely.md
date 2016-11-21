## Digiaminions esivaatimusmäärittely

Dokumentin tehtävä on määritellä projektille asetetut vaatimukset. Dokumentti on alati muuttuva, kun vaatimukset päivittyvät.

### Dokumentin versionumero

Versionumero 0.5.

### Materiaalin luokittelu

Dokumentti on julkinen.

### Oikeudet

Dokumentin omistaa Digia Finland Oy sekä ryhmä DigiaMinions.

### Sisältö
* [Johdatus](#johdatus)
* [Lyhyt tuotekuvaus](#lyhyt-tuotekuvaus)
* [Tilaaja](#tilaaja)
* [Toimittaja](#toimittaja)
* [Sidosryhmät ja asiakkaat](#sidosryhmät-ja-asiakkaat)
* [Tuotteen osa-aluejako](#tuotteen-osa-aluejako)
* [Tärkeimmät piirteet/ominaisuudet](#tärkeimmät-piirteetominaisuudet)
* [Käyttötapaukset](#käyttötapaukset)
* [Riskihallinta](#riskihallinta)
* [Käyttöliittymä prototyyppi](#käyttöliittymä-prototyyppi)

### Johdatus
Minä haluan olla johto.

## Lyhyt tuotekuvaus

Valmistettava tuote on ratkaisu lemmikkieläinten etäseurannalle ja -ruokinnalle. Tuotteen tavoite on pystyä seuraamaan lemmikin ruokailukäyttäytymisiä, valvoa ruoan riittoisuutta sekä pystyä lisäämään sitä ruokakulhoon tarvittaessa.

### Tilaaja

Digia Finland Oyj

### Toimittaja

Jyväskylän ammattikorkeakoulun, kolmannen vuosiasteen opiskelijat ryhmänä DigiaMinions:
 * Miika Avela
 * Janne Möttölä
 * Aleksi Vuorela
 * Sami Autio
 * Marko Leppälahti

## Sidosryhmät ja asiakkaat 
### Sidosryhmät
* Digia Finland Oy
* Jyväskylän Ammattikorkeakoulu

### Asiakasprofiilit
* [Asiakasprofiilit](https://github.com/DigiaMinions/Project/wiki/Analyysi#1-asiakkaan-tarpeiden-kartoitus)

## Tuotteen osa-aluejako

Fyysisen tuotteen osa-alueita

  * Keskusyksikkö - Raspberry Pi 3 Model B
  * Ruoan määrän tunnistus - 1KG Scale Load Cell Weight Weighing Sensor + HX711 AD Module
[Ebay link](http://www.ebay.com/itm/1KG-Scale-Load-Cell-Weight-Weighing-Sensor-HX711-Weighing-Sensor-24bit-AD-Module-/282067197427?hash=item41ac83ddf3:g:IHgAAOSwmfhX5f1g)

  * Ruoan lisäys ruokakulhoon - SM-S4315M Servo
  * Videokuva - Raspin oma kamera?

Tuotteen ohjelmiston osa-alueita

  * Datan keräys ja lähetys verkkoon, laitteen hallinnointi - AWS IoT
  * Kerätyn datan säilytys ja hallinnointi tietokannassa - Amazon DynamoDB
  * Kerätyn datan visualisointi käyttäjälle - Amazon QuickSight
  * Loppukäyttäjän käyttöliittymä, ruoan määrän lisäys?


## Tärkeimmät piirteet/ominaisuudet

* Ruoan määrän seuranta
* Ruoan lisääminen ruokakulhoon
* Lemmikkieläimen läsnäolon havainnointi(?)
* Videokuva ruokakulholta
* Ruoankulutuksen tilastointi ja seuranta


## Käyttötapaukset

![](http://i.imgur.com/di1Dmdf.png)

## Riskihallinta

[Riskienhallintasuunnitelma](https://github.com/DigiaMinions/Project/wiki/Riskienhallintasuunnitelma)

### Käytettävyys

## Käyttöliittymä prototyyppi
![laitteen suunnitelma](https://github.com/DigiaMinions/Project/blob/master/images/vaatimusmaarittely_01.jpg)
Palveluun liittyvä yleinen prototyyppi (ei ominaisuuskohtainen)

## Arkkitehtuuri prototyyppi
![](https://raw.githubusercontent.com/DigiaMinions/Project/master/images/arkkitehtuuri.png)

### Prototyypin esittely
### Tarvittavat tiedot prototyypin tarkasteluun
## Linkki prototyyppiin
## Yhteyshenkilö

##  Julkaisusuunnitelma ja priorisointi
### Priorisointi 
#### 1. DynamoDB, AWS IoT
Tietokannan luominen, IoT-portaalin konfigurointi ja integrointi tietokantaan
#### 2. Rauta
##### Kokoaminen ja käyttöönotto
Antureiden liittäminen päätelaitteeseen
##### Vaadittavien ohjelmien asennus
Päätelaitteen käyttöjärjestelmän asennus (Raspbian Jessie lite), Antureiden toiminnan testaus, Yhteyden määritys AWS IoT-tiliin
#### 3. Quicksight

### Toiminnallisuudet ja toteuttamisjärjestys

## Standardit ja lähteet
### Lähteet
### Standardit

