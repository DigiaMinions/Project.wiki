## CI/CD-putki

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

## Testaussuunnitelma (IEEE829)

1. Johdanto
2. Testauksen kohde ja tavoitteet
3. Testausympäristö
4. Testauksen organisointi ja raportointi
5. Testausstrategia ja integrointisuunnitelma
6. Toimintojen testitapaukset, hyväaksymiskriteerit
7. Ei-toiminnallisten ominaisuuksien testaaminen
8. Erikoistilanteet
9. Ominaisuudet, joita ei testata
