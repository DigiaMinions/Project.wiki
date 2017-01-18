Pystytys EC2 koneeseen, jossa pyörii Amazon Linux AMI.

**installnode.sh**
(Ajetaan koneen luomisen yhteydessä)

    #!/bin/sh
    curl -sL https://rpm.nodesource.com/setup_4.x | bash - # run script to get node package
    yum -y install nodejs # install node via yum

**startnode.sh**
(Ajetaan aina käynnistyksen yhteydessä -> lisätään scriptin ajo filuun _/etc/rc.local_)

    iptables -t nat -I PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 9000 # redirect port 80 (http) to 9000 (node)
    cd /home/ec2-user # home folder
    npm install # install all node dependencies
    killall node # kill existing node processes
    npm run dev # run scripts (webpack bundle) in dev mode
    ./node_modules/.bin/forever start server.js # start node via forever