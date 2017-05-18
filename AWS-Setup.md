## Instructions

To host this web application on an AWS EC2 instance, perform the following:

1. [Create an Ubuntu AWS EC2 Instance](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
2. [Create AWS Elastic Cluster](http://docs.aws.amazon.com/elasticsearch-service/latest/developerguide/what-is-amazon-elasticsearch-service.html)
3. Select modify access policy on your elastic cluster and add the ip address of your EC2 instance and optionally your dev machine (for access to Kibana and testing). 
4. [Install Golang 1.8.1](https://tecadmin.net/install-go-on-ubuntu/)
5. Run 'go get github.com/naturalistic/profitablemovie' & 'go build'
6. [Configure your EC2 Instance to run your Golang application](https://evanbyrne.com/blog/go-production-server-ubuntu-nginx)

