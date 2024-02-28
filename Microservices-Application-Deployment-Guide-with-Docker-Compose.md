This document provides guidelines for deploying a microservices-based application using Docker Compose. The application architecture includes several microservices, a front-end UI, and a MySQL database. This guide will walk you through the steps to use Docker Compose for orchestrating the containers and setting up the environment efficiently.

## Prerequisites

- Docker and Docker Compose installed on your machine.
- Basic understanding of Docker concepts (images, containers, Dockerfile).
- Basic understanding of Docker Compose.

## Project Structure

The root directory of the application contains a `docker-compose.yml` file, which is essential for defining and running multi-container Docker applications. Each microservice, along with the UI and MySQL database, is configured within this file. The microservices included are:

- **Gateway**: Routes incoming requests to appropriate microservices.
- **Users**: Handles authentication and user management.
- **Customers**: Manages customer-related operations.
- **Enrollment**: Deals with application enrollments.
- **Course**: Handles course-related services for both admin and frontend.

A `.env` file is used for configuring environment variables, including custom port assignments to avoid internal port conflicts.

## Configuration Steps

### 1. Environment Variables

Before starting the services, configure the required environment variables in the `.env` file. This includes port numbers and database credentials. The `.env` file allows for easy customization and ensures that your setup works seamlessly on your local machine.

### 2. Docker Compose

Navigate to the root directory where `docker-compose.yml` is located. Use the following command to start all services defined in the Docker Compose file:

```bash
docker-compose up
```

This command will pull the necessary images, build the containers for each service, and start them. It includes:

- Microservices as defined above.
- UI for the frontend.
- MySQL database initialized with some sample data.

### 3. Custom Ports

If you encounter port conflicts or prefer to use specific ports on your local machine, modify the `.env` file accordingly. Docker Compose will use these values to override the default port settings in the `docker-compose.yml` file.

### 4. Database Credentials

The MySQL database credentials can also be customized via the `.env` file. This flexibility ensures that you can easily switch environments or credentials without modifying the Docker Compose file directly.

### 5. Individual Service Deployment

Each service, including the UI and each microservice, can be individually containerized using the Dockerfile located in their respective root directories. This is useful for development, testing, or deployment purposes where you might not need to run the entire stack.

To build and run an individual service, navigate to the service's directory and execute:

```bash
docker build -t service-name .
docker run -d -p local-port:container-port service-name
```

Replace `service-name`, `local-port`, and `container-port` with the appropriate values for the service you're deploying.

## Conclusion

Following this guideline will set up your microservices application, including a front-end UI and a MySQL database, using Docker Compose. Customizing ports and database credentials through the `.env` file offers flexibility and ease of use for local development environments. Additionally, the ability to dockerize each service individually provides versatility for development and deployment workflows.