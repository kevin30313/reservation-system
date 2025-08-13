Sistema de Reservas - Arquitectura Híbrida y de Contenedores
Este proyecto implementa un sistema de reservas de recursos y espacios, diseñado con una arquitectura de microservicios. La solución combina la flexibilidad de los contenedores en la nube de AWS con la necesidad de integrar sistemas y datos existentes en una infraestructura local.

1. Índice
2. Arquitectura del Proyecto

3. Tecnologías Utilizadas

4. Guía de Desarrollo Local

5. Microservicios

6. Despliegue en Producción

7. Contribución

2. Arquitectura del Proyecto
La arquitectura se basa en un modelo híbrido y de microservicios. Los servicios de la nube ahora se ejecutan en contenedores en instancias EC2, lo que proporciona un mayor control sobre el entorno. La solución se divide en dos entornos principales conectados de forma segura:

Entorno Local (On-Premise): Contiene la infraestructura y los sistemas heredados que no se migran a la nube.

Entorno de Nube (AWS): Contenedores gestionados de microservicios que ejecutan la lógica de negocio en instancias EC2.

Puedes visualizar la arquitectura completa en el siguiente diagrama:

Diagrama de Arquitectura (PlantUML)

3. Tecnologías Utilizadas 🛠️
Categoría	Tecnologías
Cloud Computing	Amazon EC2, Amazon ECS, Application Load Balancer, Amazon API Gateway, Amazon RDS, Amazon S3, SQS, SNS, CloudWatch
Desarrollo Local	Docker, Docker Compose, PostgreSQL (Contenedor), DynamoDB Local (Contenedor)
Lenguajes y Frameworks	Node.js, Python, (otros, si aplica)
Bases de Datos	PostgreSQL, DynamoDB

Exportar a Hojas de cálculo
4. Guía de Desarrollo Local 🚀
Para levantar el entorno de desarrollo en tu máquina, necesitas tener Docker y Docker Compose instalados.

4.1. Prerrequisitos
Docker

Docker Compose

4.2. Primeros Pasos
Clona el repositorio:

Bash

git clone [URL_del_repositorio]
cd [nombre_del_repositorio]
Levanta el entorno de contenedores:
Este comando construirá las imágenes de tus microservicios y levantará todos los contenedores de bases de datos y brokers de mensajes locales.

Bash

docker-compose up --build -d
Verifica los servicios:
Confirma que todos los contenedores se han iniciado correctamente.

Bash

docker-compose ps
Detén el entorno:
Cuando termines de trabajar, puedes detener y eliminar los contenedores.

Bash

docker-compose down
5. Microservicios
Servicio	Propósito	Puerto Local
user-service	Gestión de perfiles de usuario y autenticación.	8001
space-service	Gestión del inventario de espacios y recursos.	8002
reservation-service	Lógica principal para crear, modificar y cancelar reservas.	8003
legacy-access-service	Actúa como una interfaz para acceder de forma segura a la base de datos local.	8004
notification-service	Envía notificaciones asíncronas a los usuarios.	N/A

Exportar a Hojas de cálculo
6. Despliegue en Producción ☁️
El despliegue en producción se gestiona a través de una pipeline de CI/CD (Integración y Despliegue Continuos) que utiliza herramientas como CloudFormation o Terraform para aprovisionar la infraestructura como código. Los microservicios se construyen como imágenes de Docker, se almacenan en Amazon ECR y se despliegan en un clúster de Amazon ECS que utiliza instancias EC2 lanzadas desde una AMI. Un Application Load Balancer gestiona la distribución del tráfico.

7. Contribución
Si deseas contribuir, por favor sigue estos pasos:

Haz un fork del proyecto.

Crea una nueva rama (git checkout -b feature/nueva-funcionalidad).

Realiza tus cambios y confirma (git commit -am 'feat: Agrega nueva funcionalidad').

Envía tus cambios (git push origin feature/nueva-funcionalidad).

Abre un Pull Request.