## Testaussuunnitelma (IEEE829)

## 1. Johdanto

Testaussuunnitelmadokumentin tavoitteena on kuvata järjestelmälle suoritettavat testit ja näiden odotetut tulokset.

## 2. Testauksen kohde ja tavoitteet

Testauksen kohteena on Digialle tuottamamme IoT-stack ratkaisu. Automatisoiduilla testeillä varmistamme järjestelmän toiminnan muutosten jälkeen, joita tulee jatkuvasti kehityksen aikana. Järjestelmän oleelliset funktiot, erityisesti dataa käsittelevät, testataan huolella. Näin varmistetaan esitettävän datan oikeellisuus, joka on erittäin tärkeää tuotteemme kannalta.

## 3. Testausympäristö

### CI/CD-putki

Toteutetaan nelivaiheinen CI/CD-putki tutoriaalin mukaan:
[https://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html](https://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html)

1. Versionhallinta **Github**
  * Uudet muutokset koodiin pusketaan Githubiin

2. Jatkuva integraatio **Jenkins**
  * Hostataan Jenkins build-serveri Amazon EC2 instanssiin, oikeudet IAM rolen kautta

3. Testausautomaatio **Jenkins**
  * Uuden buildin yhteydessä ajetaan testit läpi Jenkinsillä automaattisesti

4. Jatkuva julkaisu **AWS CodePipeline**
  * Asennetaan Jenkinsiin AWS CodePipeline Plugin

## 4. Testauksen organisointi ja raportointi
## 5. Testausstrategia ja integrointisuunnitelma
## 6. Toimintojen testitapaukset, hyväaksymiskriteerit
## 7. Ei-toiminnallisten ominaisuuksien testaaminen
## 8. Erikoistilanteet
## 9. Ominaisuudet, joita ei testata
