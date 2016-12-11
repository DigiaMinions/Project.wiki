## Testaussuunnitelma (IEEE829)

## 1. Johdanto

Testaussuunnitelmadokumentin tavoitteena on kuvata järjestelmälle suoritettavat testit ja näiden odotetut tulokset.

## 2. Testauksen kohde ja tavoitteet

Testauksen kohteena on Digialle tuottamamme IoT-stack ratkaisu. Automatisoiduilla testeillä varmistamme järjestelmän toiminnan muutosten jälkeen, joita tulee jatkuvasti kehityksen aikana. 

Järjestelmän oleelliset funktiot, erityisesti dataa käsittelevät, testataan huolella. Näin varmistetaan esitettävän datan oikeellisuus, joka on erittäin tärkeää tuotteemme toiminnan kannalta.

## 3. Testausympäristö

### CI/CD-putki

<!-- Toteutetaan nelivaiheinen CI/CD-putki käyttäen **AWS CodePipelineä** tutoriaalin mukaan: [https://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html](https://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html)

1. Versionhallinta **Github**
  * Uudet muutokset koodiin pusketaan Githubiin
  * Käytetään erillisiä brancheja featureiden kehittämiseen
  * Featureiden valmistuttua ne mergetään dev-branchiin
  * Dev-branchi mergetään masteriin kun homma todetaan toimivaksi

2. Jatkuva integraatio **Jenkins**
  * Hostataan Jenkins build-serveri Amazon EC2 instanssiin, oikeudet IAM rolen kautta
  * Asennetaan Jenkinsiin AWS CodePipeline Plugin
  * Vältytään yhteensopivuus ongelmilta myöhemmin. Ne huomataan heti, kun integraatio tehdään jokaisen muutoksen yhteydessä
  * Buildi tehdään aina samalle alustalle, vältytään "Kyllä tämä toimi minun koneellani..." -ongelmalta

3. Testausautomaatio **Jenkins**
  * Uuden buildin yhteydessä ajetaan testit läpi Jenkinsillä automaattisesti
  * Testaus framework: [Mocha](https://mochajs.org/)?
    * Mm. [SC5 serverless boilerplate](https://github.com/SC5/sc5-serverless-boilerplate) käyttää Mochaa 

4. Jatkuva julkaisu **AWS CodeDeploy**
  * Julkaistaan automaattisesti uusin versio jokaisen onnistuneen buildin jälkeen
  * Julkaisu tapahtuu Amazon EC2 instanssiin

## 4. Testauksen organisointi ja raportointi

Automatisoidut testit ajetaan aina uuden buildin yhteydessä. Jenkinsin JUnit-plugarilla tuotetaan automaattisesti testiraportit, joissa esitellään testiajoista saadut tulokset muodossa, jonka perusteella on mahdollisimman helppoa tehdä tarvittavat muutokset. -->

1. Versionhallinta **Github**
  * Uudet muutokset koodiin pusketaan Githubiin
  * Käytetään erillisiä brancheja featureiden kehittämiseen
  * Featureiden valmistuttua ne mergetään dev-branchiin
  * Dev-branchi mergetään masteriin kun homma todetaan toimivaksi

2. Jatkuva integraatio / deployment **AWS CodePipeline**
  * Muutokset pullataan Githubista
  * Niistä buildataan uusi versio
  * Uutta versiota vasten ajetaan testit
  * Mikäli testit menevät läpi, niin suoritetaan deployment tuotantoon
  
## 5. Testausstrategia ja integrointisuunnitelma

Osa komponenteista saatetaan mockupata ennen toteuttamista. Näitä mockupeja käytetään integrointien testaamisessa ennen kuin oikeat komponentit ovat saatavilla.

## 6. Toimintojen testitapaukset, hyväksymistestit

| Testitapaus | Odotettu tulos |
| ------------- |:-------------:|
| Käyttäjä kirjautuu sisään web-applikaatioon | Käyttäjä pääsee sisään hallitsemaan laitetta |
| Käytäjä luo profiilin koiralleen | Koiran profiili tietoineen tallennetaan kantaan |
| Käyttäjä lisää ruokaa kuppiin napilla | Laite syöttää ruokaa kuppiin |
| Käyttäjä luo päivittäisen, ajastetun "Meal Planin" | Laite syöttää ruokaa kuppiin automaattisesti määriteltyjen aikojen mukaan |
| Käyttäjä klikkaa auki näkymän kupin tämän hetkisestä ruoka tilanteesta | Piirretään kuva ruudulle, kuinka paljon kupissa on ruokaa |
| Käyttäjä klikkaa auki näkymän ruokailuun liittyvistä graafeista | Piirretään graafit ruudulle |
| Käyttäjä klikkaa auki live stream näkymän | Näytetään live stream web-kameran välityksellä |

## 7. Ei-toiminnallisten ominaisuuksien testaaminen

Mikäli aika riittää, suoritetaan skaalautuvuus- ja suorituskykytestejä, joilla pyritään selvittämään valitun stack rakenteen valmiutta tuotannossa käyttämiselle.

## 8. Erikoistilanteet

Projektin edetessä pyritään ajattelemaan mitkä voisivat olla niitä erikoistilainteita, joita tuotteen käytössä saattaisi ilmetä. Näille tehdään testejä riippuen tilanteen vakavuudesta.

## 9. Ominaisuudet, joita ei testata

Käyttöliittymän käyttäjäystävällisyyttä ja käytettävyyttä tullaan testaamaan joko vähän tai ei ollenkaan.