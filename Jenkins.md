Jenkings :
end to end automation called as integration 
1-code is compatiable to the modules 
2-code is compatiable with security patches 
Continous integration :
a>checking the compatibility of the change you have made with thee remannig code base or modules of an application .
b>CI not help to fix the bug.
Why CI
a>CI helps in reductions in efforts
b>Number of components
c>Number of Bugs
d>Paraller development
e>time from last integration 
Benifits 
1-Project managment 
2-Code Quality 
3-Automation
4-Monitering 
Best practice 
1-structured surce Repository
2-Automated Build and testing
3-Maximum code coverage
4-Frequent logical commit
5-Faster Builds
6-Build monitering 
7-Atomated Deployment
Continous Integration /Continous Delivery /Continous Deploymnet
CI_CD
life cycle 
Continous Integration 
Commit-->Build-->Test-->Acceptance testing-->Production(Manual)
Continous Delivery 
Commit-->Build-->Test-->Acceptance testing-->Production(Automated with Approval)
example:apllication upgrade for mobile phone /pc (facebook application)
Continous Deployment
Commit-->Build-->Test-->Acceptance testing-->Production(Auto)
examlpe:gmail,facbook(for facebook.com)
Blue green deployment :without any loss of time frame 

Jenkins:Automation tool /open source
Jenkins is like a Butler who do every task for you.
Open source automation server which can be used to automate all sort of task related to building ,testing,and deploying software.
There are unmber of plugins more that 1300 for the our requirment .
Inbuild funcatinallity :trigger bash script,shell script

Default port for jenkins is 8080 
Commands 
How we start the Jenkins with demon mode 
#docker run -d -p 8085:8080 -v var/jenkins_home:/var/jenkins_home --name jenkins jenkins/jenkins:lts
=>docker run -dpv 8085:8080 /var/jenkins_home:/var/jenkins_home --name jenkins jenkins/jenkins:lts 
=>lts--logn term support 
[centos@ip-172-31-37-182 ~]$ docker run -d -p 8085:8080 -v /var/jenkins_home:/var/jenkins_home --name jenkins jenkins/jenkins:lts
0db06f97565789f6883cad2be3c075c6f299ceb9ad3234c9f4922cea7493ef6a
#docker image 
O/p: jenkins/jenkins               lts                 5721a6cac43c        9 days ago          572MB
container is exit not in up and runnnig state :
[centos@ip-172-31-37-182 /]$ docker logs 0db06f97565789f6883cad2be3c075c6f299ceb9ad3234c9f4922cea7493ef6a
touch: cannot touch '/var/jenkins_home/copy_reference_file.log': Permission denied
Soluction :sudo chmod 777 var/jenkins_home/ for set the permission for the container.
New container id:70d6ce46b69989e717bd417c4dc3d03986ee96691bd017ae5b35018f1b4e1ede
For the acess :
Steps :
1-ipaddress:port (54.156.47.155:8085) on internet expo giving the screen as below :
 

[centos@ip-172-31-37-182 /]$ cat /var/jenkins_home/secrets/initialAdminPassword
0549098dbe304cbd8cbc79602063b1af
commands 
#docker container prune

 

 

 
 
 
Build Executor :aAre in master and slave combination ir run on the bases of first IN first out FIFO.
manage jenkins:
setting :
 

Security:
 
Globle tool :
 
Manage Plugins:
 
1-Matrix Authorization Strategy
2-Active ad
3-azure 
4-git

New Item:
 

 
Discard old Build :
 
This project is parameterized:
 
Source code manegemnt :
 

manage jenkins-->golbale tool configuration -->add mevan
 

Build trigger :
 
add :goals 
Build and then trigger the job 
how to see the output:on console:Build now 
How to check the Build History :for the build job.
 


























 




 








