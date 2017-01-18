Noudatettu pitkälti seuraavia ohjeita:

* [http://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-cc.html](http://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-cc.html)
* [https://aws.amazon.com/blogs/devops/automatically-deploy-from-github-using-aws-codedeploy/](https://aws.amazon.com/blogs/devops/automatically-deploy-from-github-using-aws-codedeploy/)

## Huomioita pystytykseen liittyen

Reposta, josta CodeDeploy hakee sorsakoodit, tulee löytyä juuresta _appspec.yml_-filu. Filussa määritellään, kuinka deployment tapahtuu.

**Filun struktuuri:**

	version: version of your application
	os: operating system of your deployment targets
	files: name of the files copied to deployment target
	permissions: how permissions are applied to files copied to deployment target
	hooks: scripts to run at specific deployment lifecycle events during the deployment

**appspec.yml** (Esimerkki, jossa deployment tapahtuu Apache web-serverille)

	version: 0.0

	os: linux
	files:
	   - source: /
		 destination: /var/www/html
	permissions:
	   - object: /var/www/html
		 pattern: "**"
		 owner: apache
		 group: apache
		 mode: 755
		 type:
		   - file
	hooks:
	   BeforeInstall:
	   - location: Scripts/installapache.sh
		 runas: root
	   - location: Scripts/startapache.sh
		 runas: root
	   AfterInstall:
	   - location: Scripts/restartapache.sh
	         runas: root


**CodeDeploy agentin asennus scripti**
(Ajetaan EC2 instanssin luonnin yhteydessä)

    #!/bin/bash
    yum -y update
    yum install -y ruby
    yum install -y aws-cli
    cd /home/ec2-user
    aws s3 cp s3://aws-codedeploy-eu-west-1/latest/install . --region eu-west-1
    chmod +x ./install
    ./install auto

**CodeDeploy access Github userille:** 
(luodaan policy IAM userille, joka sallii deploymentin luomisen)

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Action": [
            "codedeploy:GetDeploymentConfig",
            "codedeploy:RegisterApplicationRevision",
            "codedeploy:GetApplicationRevision",
            "codedeploy:CreateDeployment"
          ],
          "Effect": "Allow",
          "Resource": "*"
        }
      ]
    }