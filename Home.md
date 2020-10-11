Welcome to the SQSDockerListenerNodejs wiki!

Acá se describe como subir este docker en una instancia con ecs

mplementación de reversator en un Docker con Nodejs
Para lograr esto vamos a utilizar ECS(es un servicio de orquestación de contenedores completamente administrado), para lo que necesitamos:

1.Container definifition: la imagen base que vamos a utilizar del ECR.

2.Task definition: Acá se define donde vamos a desplegar ese docker si en un FARGATE o en una instancia de EC2, para nuestro caso como es un servidor que necesita estar 24/7 leyendo mensaje es una instancia de EC2

3.Servicio Acá se define el task definition y el número de tareas a ejecutar

4.Cluster que es donde se va ejecutar la instancia de EC2 con nuestro docker.


Creación de la imagen base en ECR 
Acá construimos nuestro docker, este docker consta de una lectura continua de la cola y un Docker file. Esta imagen de este docker la debemos subir a  un repositorio de ECR.

En este repo está la info:  https://github.com/dani-or/SQSDockerListenerNodejs

Crear repo ECR: aws ecr create-repository --repository-name backout-retry-transactions

Hacer push al respositorio ECR 

aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 789027019283.dkr.ecr.us-east-1.amazonaws.com

docker build -t backout-retry-transactions .

docker tag backout-retry-transactions:latest 789027019283.dkr.ecr.us-east-1.amazonaws.com/backout-retry-transactions:latest

docker push 789027019283.dkr.ecr.us-east-1.amazonaws.com/backout-retry-transactions:latest

 

Creación del container definition y del task definition
Acá se debe indicar que es una instancia de EC2 y apuntar al repositorio de la imagen

aws ecs register-task-definition --cli-input-json file://task.json

{
  "requiresCompatibilities": [
    "EC2"
  ],
  "containerDefinitions": [
    {
      "name": "containerDefinitionReversator",
      "image": "789027019283.dkr.ecr.us-east-1.amazonaws.com/backout-retry-transactions",
      "memory": 128,
      "essential": true,
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 80,
          "protocol": "tcp"
        }
      ]
    }
  ],
  "family": "taskDefinitionReversator"
}
 

Creación de clúster
Acá se espefica el tipo de instancia "t2.micro" para que sea gratis, se le asigna el rol que va tener la instancia(Este rol contiene todos los permisos que debe tener el docker para mi caso es full access sobre la cola)

{
  "instanceType": "t2.micro",
  "keyPairName": "daniela",
  "clusterSize": 1,
  "iamRoleName": "arn:aws:iam::789027019283:instance-profile/ecsInstanceRole",
  "clusterName": "mycluster",
  "vpcId": "",
  "subnetIds": "",
  "autoAssignPublicIp": "INHERIT",
  "vpcCidr": "10.0.0.0/16",
  "subnetCidr1": "10.0.0.0/24",
  "subnetCidr2": "10.0.1.0/24",
  "securityGroupId": "",
  "securityIngressCidrIp": "0.0.0.0/0",
  "securityIngressFromPort": 80,
  "securityIngressToPort": 80,
  "ebsVolumeSize": 22,
  "useSpot": "false",
  "spotPrice": null,
  "spotAllocationStrategy": "diversified",
  "ecsAmiId": "ami-0c1f575380708aa63",
  "deviceName": "/dev/xvdcz",
  "isWindows": false,
  "iamSpotFleetRoleArn": null,
  "rootDeviceName": "/dev/xvda",
  "rootEbsVolumeSize": 30,
  "configureRootVolume": true,
  "configureDataVolume": false
}

Creación del servicio
Sobre el cluster creado anteriormente se debe crear un servicio para que se inicie la tarea 

{
  "launchType": "EC2",
  "serviceName": "myservice",
  "taskDefinition": "mytaskdefinition:1",
  "desiredCount": "1",
  "loadBalancers": [],
  "placementConstraints": [],
  "placementStrategies": [
    {
      "type": "spread",
      "field": "attribute:ecs.availability-zone"
    },
    {
      "type": "spread",
      "field": "instanceId"
    }
  ],
  "deploymentConfiguration": {
    "minimumHealthyPercent": 100,
    "maximumPercent": 200
  },
  "schedulingStrategy": "REPLICA",
  "enableECSManagedTags": true
}

Inmediatamente se crea esto se corre un instancia de EC2 con el docker , para poder ver los logs del docker nos podemos conectar a la instancia de EC2 por SSH habilitadon el puerto 22.

 