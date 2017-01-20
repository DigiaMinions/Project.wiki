## Digiaminions esivaatimusmäärittely

Dokumentin tehtävä on määritellä projektille asetetut vaatimukset. Dokumentti on alati muuttuva, kun vaatimukset päivittyvät.

### Dokumentin versionumero

Versionumero 0.73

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
* [Testaus](#testaus)
* [Prototyyppi](#prototyyppi)
* [Yhteyshenkilö](#yhteyshenkilö)
* [Julkaisusuunnitelma ja priorisointi] (#julkaisusuunnitelma-ja-priorisointi)


### Johdatus
Projekti on toteutettu kursseille IIO12110 - Ohjelmistotuotannon käytännöt, sekä IIO12200 - Ohjelmistoprojekti, Jyväskylän Ammattikorkeakoulussa, Ohjelmistotekniikan linjalla IIO14S1. Projektin tilaajana toimii Digia Finland Oyj.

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
* Digia Finland Oyj
* Jyväskylän Ammattikorkeakoulu

### Asiakasprofiilit
* [Asiakasprofiilit](https://github.com/DigiaMinions/Project/wiki/Analyysi#1-asiakkaan-tarpeiden-kartoitus)

## Tuotteen osa-aluejako

Fyysisen tuotteen osa-alueita

  * Keskusyksikkö - Raspberry Pi 3 Model B
  * Ruoan määrän tunnistus - 1KG Scale Load Cell Weight Weighing Sensor + HX711 AD Module
[Ebay link](http://www.ebay.com/itm/1KG-Scale-Load-Cell-Weight-Weighing-Sensor-HX711-Weighing-Sensor-24bit-AD-Module-/282067197427?hash=item41ac83ddf3:g:IHgAAOSwmfhX5f1g)

  * Ruoan lisäys ruokakulhoon - SM-S4315M Servo
  * Videokuva (Optionaalinen) - Raspin oma kamera

Tuotteen ohjelmiston osa-alueita

  * Datan keräys ja lähetys verkkoon, laitteen hallinnointi, ruoan lisäys - AWS IoT
  * Kerätyn mittausdatan säilytys ja hallinnointi tietokannassa - Graphite (Amazon EC2)
  * Asiakastietojen säilytys ja hallinnointi tietokannassa - MySql (Amazon RDS)
  * Kerätyn datan visualisointi - Grafana (Amazon EC2)
  * Loppukäyttäjän käyttöliittymä - Verkkosivu (Amazon EC2)


## Tärkeimmät piirteet/ominaisuudet

* Ruoan määrän seuranta
* Ruoan lisääminen ruokakulhoon
* Lemmikkieläimen läsnäolon havainnointi(?)
* Videokuva ruokakulholta(?)
* Ruoankulutuksen tilastointi ja seuranta


## Käyttötapaukset

![](http://i.imgur.com/di1Dmdf.png)

## Riskihallinta
[Riskienhallintasuunnitelma](https://github.com/DigiaMinions/Project/wiki/Riskienhallintasuunnitelma)

## Testaus
[Testaussuunnitelma](https://github.com/DigiaMinions/Project/wiki/Testaussuunnitelma)

## Prototyyppi

### Fyysisen tuotteen prototyyppi
![laitteen suunnitelma](https://github.com/DigiaMinions/Project/blob/master/images/vaatimusmaarittely_01.jpg)

### Softan rakenteen prototyyppi
Softa-arkkitehtuuri v0.4
![](https://raw.githubusercontent.com/DigiaMinions/Project/master/images/softa-arkkitehtuuri_03.jpg)

## Yhteyshenkilö
Petri Rosenström, Digia Finland Oyj

##  Julkaisusuunnitelma ja priorisointi
### Priorisointi 
#### 1. AWS IoT, AWS RDS, AWS Lambda, Graphite, Grafana
Tietokannan luominen, IoT-portaalin konfigurointi ja integrointi tietokantaan. Power BI:n yhdistäminen tietokantaan ja datan visualisointi
#### 2. Kehittäjäkehyksen automointi ja optimointi
Codepipelinen integrointi jatkuvaan julkaisuun ja scriptattu ympäristön pystytys

#### 3. Rauta
##### Kokoaminen ja käyttöönotto
Antureiden liittäminen päätelaitteeseen
##### Vaadittavien ohjelmien asennus
Päätelaitteen käyttöjärjestelmän asennus (Raspbian Jessie lite), Antureiden toiminnan testaus, Yhteyden määritys AWS IoT-tiliin



