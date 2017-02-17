# Asennus ja käyttöönotto
## Esivaatimukset
### Kytkennät
Ennen laitteen käynnistämistä tulisi antureiden ja servojen liitosten Raspberry Pin kanssa olla kytkettynä. Alla kuva Raspberry Pin GPIO-pinneistä ja ohjeet liitäntöjen kytkemiseen.
![Raspberry Pi 3 GPIO pins](https://raw.githubusercontent.com/DigiaMinions/Project/dev/images/raspberrygpiopins.png)
#### Load Cell & HX711 -AD-muunnin
#### Ylempi servo - Power HD HD9001MG
#### Alempi servo - Power HD HD6001MG

### Tiedostot
Ohjelmiston automaattisen käynnistyksen vuoksi laitteessa tulee käyttää absoluuttisia polkuja ja siten ohjelmisto tulee asentaa laitteen juureen kansioon "feeder". Kansioon sijoitettavat pakolliset tiedostot ovat:
- createcert.py
- FeederProgram.py
- JSONMaker.py
- start.sh
- init.sh

### Sertifikaatit
"feeder"-kansion sisällä tulee olla "cert"-kansio ja tämän sisällä "default". "default"-kansioon kuuluvat käyttöönoton yhteydessä AWS:n sertifikaatit nimiltään:
- 4847123d22-certificate.pem.crt
- 4847123d22-private.pem.key
- 4847123d22-public.pem.key

Sertifikaateja ei ole tallennettu GitHubiin vaan ovat noudettavissa AWS IoT:sta, Security/Certificates-välilehdestä nimellä `4847123d22`

### Rakenne
Laitteen tiedostorakenne ensikäyttöönotossa tulisi näyttää seuraavanlaiselta

	/
	`-- feeder
		| -- createcert.py
		| -- FeederProgram.py
		| -- idconf.py
		| -- JSONMaker.py
		| -- start.sh
		| -- init.sh
		`-- cert
			`-- default
				| -- 4847123d22-certificate.pem.crt
				| -- 4847123d22-private.pem.key
				| -- 4847123d22-public.pem.key

## Ensikäyttöönotto
### Ohjelmiston automaattinen suorittaminen käynnistyksen yhteydessä
Kun tarvittavat tiedostot löytyvät laitteesta, tulee ajaa init.sh pääkäyttäjän oikeuksin komennolla
		bash /feeder/init.sh
Skripti merkitsee start.sh:n käynnistymään automaattisesti jokaisen laitteen käynnistyksen yhteydessä. `init.sh`:n ajon jälkeen laite on käyttövalmis ja voidaan sammuttaa.

### start.sh -käynnistysskripti
Jokaisen käynnistyksen yhteydessä `start.sh` huolehtii seuraavista toiminnoista:
- Varmistaa että internet-yhteys on käytettävissä, jää odottamaan mikäli yhteys ei ole saatavilla
- Tarkistaa onko laitepäivityksiä saatavilla laitteen muistissa ja asentaa tarvittaessa
- Tarkistaa löytyykö laitteesta seuraavat asiat sekä noutaa ja asentaa tarvittaessa:
    - AWS IoT Root CA -sertifikaatti
    - AWS IoT SDK
    - abyz.co.uk:n PiGPIO -kirjasto
    - abyz.co.uk:n HX711 -AD-muuntimen kirjasto
    - Apache Subversion
- Tarkistaa, onko PiGPIO -daemon päällä, käynnistää tarvittaessa
- Tarkistaa, puuttuvatko laitekohtaiset sertifikaatit ja ovatko oletussertifikaatit tallella. Mikäli uusia sertifikaateja ei ole vielä luotu, ajaa ohjelman `createcert.py`
- Kun tarvittavat ohjelmat on asennettu, uudet sertifikaatit luotu ja vanhat tuhottu, ajaa pääohjelman `FeederProgram.py`

### Rakenne
Kun ohjelmisto on ajettu ensimmäisen kerran ja kaikki tarvittava on noudettu ja asennettu, on laitteen tiedostorakenne muuttunut ja näyttää seuraavalta:

	/
	|-- root-CA.crt
	`-- aws-iot-sdk
	`-- feeder
		| -- createcert.py
		| -- FeederProgram.py
		| -- HX711.py
		| -- idconf.py
		| -- JSONMaker.py
		| -- schedule.dat
		| -- schedule_fedtoday.dat
		| -- start.sh
		| -- init.sh
		| -- todaysnumber.dat
		`-- cert
			| -- laitekohtainen.crt
			| -- laitekohtainen.pem.key
			| -- laitekohtainen.pem.key
			`-- default
		`-- PIGPIO
			|-- ...

# Ohjelmiston toiminta
## createcert.py
## FeederProgram.py