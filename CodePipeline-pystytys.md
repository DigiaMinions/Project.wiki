Noudatettu pitkälti seuraavia ohjeita:

* [http://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-cc.html](http://docs.aws.amazon.com/codepipeline/latest/userguide/getting-started-cc.html)
* [https://aws.amazon.com/blogs/devops/automatically-deploy-from-github-using-aws-codedeploy/](https://aws.amazon.com/blogs/devops/automatically-deploy-from-github-using-aws-codedeploy/)

Muutamia huomioita pystytykseen liittyen:

* Reposta, josta CodeDeploy hakee sorsakoodit, tulee löytyä juuresta _appspec.yml_-filu. Filussa määritellään, kuinka julkaisu tapahtuu.

Filun struktuuri ja selitykset:

	version: 0.0
	os: operating-system-name
	files: source-destination-files-mappings
	permissions: permissions-specifications
	hooks: deployment-lifecycle-event-mappings

Version: version of your application

OS: Operating system of your deployment targets, i.e.: Linux or Windows

Files: name of the files copied to deployment target

Permissions: how permissions are applied to files copied to deployment target

Hooks: scripts to run at specific deployment lifecycle events during the deployment. The available event hooks are:

    * ApplicationStop: events to be performed when application is stopped
    * DownloadBundle: occurs when CodeDeploy agent downloads bundle from S3 bucket
    * BeforeInstall: occurs before AWSCodeDeploy starts deployment of application code to deployment target
    * Install: AWSCodeDeploy copies files to deployment targets
    * AfterInstall: occurs once files are copied and installed to deployment targets
    * ApplicationStart: occurs just before your application revision is started on the deployment target
    * ValidateService: occurs after the service has been validated

**appspec.yml**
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

CodeDeploy access Github userille:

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