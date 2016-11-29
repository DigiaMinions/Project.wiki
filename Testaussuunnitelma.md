## CI/CD-putki

Toteutetaan nelivaiheinen CI/CD-putki tutoriaalin mukaan:
[https://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html](https://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-4.html)

1. Versionhallinta **Github**
  * Uudet muutokset koodiin pusketaan Githubiin

2. Buildaus **Jenkins**
  * Hostataan Jenkins build-serveri Amazon EC2 instanssiin, oikeudet hoidetaan IAM rolen kautta

3. Testausautomaatio **Jenkins**
  * Uuden buildin yhteydessä ajetaan testit läpi Jenkinsillä automaattisesti

4. Jatkuva julkaisu **AWS CodePipeline**
  * Asennetaan Jenkinsiin AWS CodePipeline Plugin
