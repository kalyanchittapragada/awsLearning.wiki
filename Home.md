Welcome to the awsLearning wiki!

 first thing to remember , AWS always gives you ability for the following things
 
 1. any resource created can have tags for management purpose
 2. security - it can be who can access it, what ports can be open  or what netowrk it should be in.
 
 the above is applicable for any AWS resource.
 
 *******************
 

when you buy a laptop what do you check

Processor ( cpus/cores) /RAM/OS/Hard disk/network suppprts

so if you want to rent a laptop  in aws, we rent it as a virtual mechine(EC2).  

Two questions to narrow down your EC2
1. What you want to buy
2. how you want to buy/rent
3. misc - any specific restriction on sharing of the host ( tenancy)

	instance purchase options
		1. on demand  		- flat rate and  paid by second
		2. reserved 		- long term and lowest rate (all/partial/no upfront fee model)
		3. spot instances 	- unused instance power based on bidding
		4. scheduled instances ( time based renting) - 
		5. ondemand capacity reservations
		
a EC2 consists of the following components which addresses our requirements

1. AMI - Image/OS that we want it on our virutal mechine
2. instance Type -  the processing power that we need ( few instances comes with instance storage)
3. storage - how much storage we need, ( storage will be on EBS/S3/EFS)

Image can be community provided or custom generated.

Instance Type :   it refers to the processing power and cores ,Processing power in AWS is measured as part of ECU or VCPU( virtual cpu)

	Families of instances : 
	
	Micro instances  -- low , minimum 
	General - 
	Compute optimized - highiest processing power
	GPU - Graphics processing
	FPGA - 
	Memory optimized
	Storage optimized
----------------------------------------------------------------------------------------------------------------

ECS - Elastic container service, which will can run the docker images that you have supplied.  
ECS needs compute and storage , infact Cluster to run and store the images, 
AWS abstracted the ECS cluster creation  with help of FARGATE
	FARGATE gives two types of ECS cluster installatino
		1. it creates an opiniated cluster based on the instancetype
		2. it creates cluster based on EC2 configuartions
---------------------------------------------------------------------------------------------------------------------------
ECR - Elastic Container Registry ,  this stores all images which ECS or EKS will try to run.

Who can push an image ( ECR Security policy  and user must have ecr:* permissions)
how can someone push the image ( first they need to get authorization key by using "aws ecr get-login-password" then pass it to login to ecr using "docker login"

how can we isolate an application image for the application
	Repositories, respository and creating repository policy , the access to an image can be controlled.

----------------------------------------------------------------------------------------------------------------------------
EKS - Elastic kubernetes Service

Kubernetes will ahve two components 
	control plane and worker nodes
	
	1. AWS took controlplane creation responsibilty. to make sure of reslilancy
	2. worker nodes need to be provisioned by user
		1. create service role ( amazon eks service and cluster policy)
		2. create cluster VPC
		3. install kubectl and iam authenticator
		4. create eks cluster( this creates control plane) - AWS responsiblity
		5. provision worker nodes
		6. join it by giving eks svc role created then the cluster automatically joins.
	

creating eks cluster itself becomes a devops head0ache in AWS, so AWS took some responisbility to create "kubernetes control plane" this makes AWS responsibility to maintain EKS fail over and management activities


-------------------------------------------------------------------------------------------------------------------------------------

elastic bean stalk : elastic bean stalk is another way of AWS creating infrastrcture for user
this creates cluster and ec2 mechines on the basis of what you have provided when creating it.
 AWS will manage for any os updates.

---------------------------------------------------------------------------------------------------------------------------------------
https://cloudacademy.com/lab/working-amazon-ec2-auto-scaling-groups/
https://cloudacademy.com/lab/deploy-php-application-using-elastic-beanstalk/
https://cloudacademy.com/lab/run-controlled-deploy-aws-elastic-beanstalk/
https://cloudacademy.com/lab/working-application-load-balancer/
https://cloudacademy.com/lab/working-amazon-ec2-auto-scaling-groups/
https://cloudacademy.com/course/understanding-aws-lambda-to-run-scale-code/demo-creating-a-lambda-function/
https://cloudacademy.com/course/introduction-to-aws-eks/
https://cloudacademy.com/course/understanding-aws-lambda-to-run-scale-code/demo-creating-a-lambda-function/