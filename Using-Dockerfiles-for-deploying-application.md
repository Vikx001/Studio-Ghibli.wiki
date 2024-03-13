
_Replace { ENVIRONMENT)VALUE }} and {{ PORT NO }} with required values._

<u>It is always safe to use all our containers inside our own network for better communication.</u>

To create a network, use this command:

`docker network create studio-ghibil-network`

***
**Build Admin Frontend docker image and container**
***
`docker build --build-arg ENV={{ ENVIRONMENT)VALUE }} -t studio-ghibil-admin-frontend .`

`docker run --name studio-ghibil-admin-frontend-container -d -p {{ PORT NO }}:80 studio-ghibil-admin-frontend`

***
**Build Public Frontend docker image and container**
***
`docker build --build-arg ENV={{ ENVIRONMENT)VALUE }} -t studio-ghibil-public-frontend .`

`docker run --name studio-ghibil-public-frontend-container --network studio-ghibil-network -d -p {{ PORT NO }}:80 studio-ghibil-public-frontend`


***
**Build Gateway Microservice Docker image and container**
***
`docker build -t --build-arg ENV=dev studio-ghibil-gateway-service .`

`docker run --name studio-ghibil-gateway-service-container --network studio-ghibil-network -d -p {{ PORT NO }}:8880 studio-ghibil-gateway-service`

***
**Build User Microservice Docker image and container**
***

`docker build --build-arg ENV={{ ENVIRONMENT)VALUE }} -t studio-ghibil-user-service .`

`docker run --name studio-ghibil-user-service-container --network studio-ghibil-network -d -p {{ PORT NO }}:8881 studio-ghibil-user-service`


***
**Build Customer Microservice Docker image and container**
***
`docker build --build-arg ENV={{ ENVIRONMENT)VALUE }} -t studio-ghibil-customer-service .`

`docker run --name studio-ghibil-customer-service-container --network studio-ghibil-network -d -p {{ PORT NO }}:8882 studio-ghibil-customer-service`

***
**Build Enrollment Microservice Docker image and container**
***

`docker build --build-arg ENV={{ ENVIRONMENT)VALUE }} -t studio-ghibil-enrollment-service .`

`docker run --name studio-ghibil-enrollment-service-container --network studio-ghibil-network -d -p {{ PORT NO }}:8883 studio-ghibil-enrollment-service`

***
**Build Course Microservice Docker image and container**
***

`docker build --build-arg ENV={{ ENVIRONMENT)VALUE }} -t studio-ghibil-course-service .`

`docker run --name studio-ghibil-course-service-container --network studio-ghibil-network -d -p {{ PORT NO }}:8884 studio-ghibil-course-service`

***
**Build MySQL Database Docker image and container**
***

`docker build -t studio-ghibil-mysql .`

`docker run -d -p 3366:3306 --name studio-ghibil-mysql-container --network studio-ghibil-network studio-ghibil-mysql`

***

Finally, bridge the network. To bridge, use this command:

`docker network create studio-ghibil-network -d bridge`