1. Create an Ubuntu AWS EC2 Instance
http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html

2. Create AWS Elastic Cluster
http://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/what-is-amazon-elasticsearch-service.html

3. Select modify access policy on your elastic cluster and add the ip address of your EC2 instance and optionally your dev machine (for access to Kibana and testing). 

4. Configure your EC2 Instance to run your Golang application https://medium.com/@nathanborror/deploying-a-go-project-on-ec2-15ce381cf7a1. Ignore part about  Upstart

5. go get github.com/naturalistic/profitablemovie

6. Add provided systemd config file to correct location https://github.com/naturalistic/profitablemovie/blob/master/profitablemovie.service