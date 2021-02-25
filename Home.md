Welcome to the dockerfiles wiki!

`docker build -f Dockerfile -t mlmaha/mydocker .`
`docker login`
`docker push mlmaha/mydocker`




`create ec2 instance`
`add inbound rules ssh, http and https in security groups`
`download pem file`
`go to that path/directory`
`chmod 400 EC2 Key.pem`


`ssh -i "EC2 Key.pem" ec2-user@ec2-13-127-253-132.ap-south-1.compute.amazonaws.com`


`ref: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#TroubleshootingInstancesConnectingSSH`
`sudo yum install docker`
`sudo service docker start`
`sudo docker run -p 80:8080 mlmaha/mydocker`