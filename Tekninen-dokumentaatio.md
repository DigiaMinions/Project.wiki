# Tekninen dokumentaatio

## 1. Johdanto

Tämä dokumentti sisältää DigiaMinions ryhmän tekemän POC:in (Proof of concept) teknisen dokumentaation.

### 1.1	Tarkoitus ja kattavuus

Dokumentaatio on tarkoitettu kaikille, jotka ovat kiinnostuneet tuotetun POC:in teknisestä toteutuksesta. Siinä tullaan käsittelemään POC:in ympäristöä, käyttötarkoitusta sekä teknisiä yksityiskohtia.

### 1.2	Tuote ja ympäristö

Päätarkoitus projektissa oli etsiä ja testata jokin TICK -stackille vaihtoehtoinen mahdollinen stack kokonaisuus IOT (Internet of things) järjestelmille.

Järjestelmällä on selainkäyttöliittymä, josta käyttäjät voivat nähdä ja hallita omia laitteitaan.

### 1.3	Dokumentaation yleiskuva

Tämä dokumentaatio sisältää tietoa POC:in ympäristöstä, arkkitehtuurista ja joitain jatkokehitysideoita.

## 2. Järjestelmän yleiskuva

POC:in aiheeksi valittiin järjestelmä, joka mahdollistaa lemmikkien ruokintaan tarkoitettujen IOT laitteiden hallinnoimisen käyttäjäkohtaisesti. Myös näistä IOT-laitteista toteutettiin protoversio.

### 2.1	Laiteympäristö

### 2.2	Ohjelmistoympäristö

Järjestelmä on toteutettu AWS (Amazon Web Services) pilvipalvelun päälle.

Stackin komponentteja ovat:
* AWS IOT
* Graphite
* Grafana
* Nodejs / React

<img width="600" src="https://rawgithub.com/DigiaMinions/Project/master/FullStack-2.22-1251.svg">

### 2.3	Tärkeimmät reunaehdot

Tärkein reunaehto stackille oli, ettei se saanut sisältää samoja komponentteja, joita TICK stackissa on.

## 3. Arkkitehtuurin kuvaus

### 3.1	Ohjelmisto arkkitehtuuri

<!--
Tässä kohdassa esitetään yksityiskohtaisesti ohjelmiston jako osajärjes-telmiin, ohjelmiin, prosesseihin, moduuleihin, pakkauksiin ja/tai luok-kiin. Lisäksi kuvataan moduulinen välistä kommunikointia esimerkiksi tapahtumasekvenssikaavioiden avulla.
Moduuleista erotellaan "valmisosat", eli muualta sellaisenaan tai muo-katen napatut osat. Nämä seikat voi kuvata esim. moduulikaaviossa erilaisilla korostuskeinoilla.  
Tässä voidaan myös esittää nimeämiskäytäntöjä, viittauksia tyylioppai-siin yms. kaikkien moduulien toteutukseen liittyviä asioita. 

Backend of the application which communicates with database is coded with php. Actual game is made with html and javascript which gets data from php interface by using ajax. -->

### 3.2	Tietokanta-arkkitehtuuri

Järjestelmässä on kaksi tietokantaa. MySQL joka on tarkoitettu käyttäjien hallintaan sekä Graphite, johon laitteiden tuottama mittausdata tallennetaan.

Graphiten storage schema konfiguraatiot:

[[https://github.com/DigiaMinions/Project/blob/master/graphite-database.PNG|alt=Graphite Storage Schema]]

MySQL ER-kaavio:

[[https://github.com/DigiaMinions/Project/blob/master/mysql-database.png|alt=MySQL ER Graph]]

### 3.3	Virheidenkäsittely

## 4. Hylätyt ratkaisut

Alkuperäisessä suunnitelmassa stackin visualisointityökaluna oli ajatuksena käyttää Microsoftin Power Bi:tä, mutta se osottautui kelpaamattomaksi käyttötarkoituksiimme. 

## 5. Jatkokehitysideat

Suunitelmissa oli myös kameran käyttöönotto, jossa käyttäjä voisi reaaliajassa nähdä laitteelta tulevan streamin. Tämä ominaisuus jäi kumminkin toteuttamatta, joten se siirtyy jatkokehitysideoihin.

## 6. Jäljelle jääneet ongelmakohdat

Ryhmä ei keksinyt keinoa miten kameran syöte saataisiin käyttäjälle verkkosivulle.