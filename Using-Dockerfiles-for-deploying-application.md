To promote improved organization and cater to our application's various environments (testing, production), the Dockerfile(s) have been categorized within a dedicated 'Dockerfiles' folder. This folder houses distinct Dockerfiles for local development (Dockerfile.Local) and development (Dockerfile.Dev), alongside the main Dockerfile.

## Setting up Docker for Local environment:

**Dockerizing Admin Frontend**

`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-admin-frontend-local .`

`docker run --name studio-ghibil-admin-frontend-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-admin-frontend-local`

**Dockerizing Public Frontend**

`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-public-frontend-local .`

`docker run --name studio-ghibil-public-frontend-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-public-frontend-local`

**Dockerizing Gateway Service**

`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-gateway-service-local .`

`docker run --name studio-ghibil-gateway-service-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-course-service-local`

**Dockerizing Users Service**

`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-users-service-local .`

`docker run --name studio-ghibil-users-service-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-users-local`

**Dockerizing Customers Service**

`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-customers-service-local .`

`docker run --name studio-ghibil-customers-service-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-customers-local`

**Dockerizing Courses Service**

`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-courses-service-local .`

`docker run --name studio-ghibil-courses-service-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-courses-local`

**Dockerizing Enrollment Service**
`docker build -f Dockerfiles/Dockerfile.Local -t studio-ghibil-enrollment-service-local .`

`docker run --name studio-ghibil-enrollment-service-container-local --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-enrollment-local`

## Setting up Docker for Development Dev environment:

**Dockerizing Admin Frontend**

`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-admin-frontend-dev .`

`docker run --name studio-ghibil-admin-frontend-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-admin-frontend-dev`

**Dockerizing Public Frontend**


`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-public-frontend-dev .`

`docker run --name studio-ghibil-public-frontend-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-public-frontend-dev`

**Dockerizing Gateway Service**

`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-gateway-service-dev .`

`docker run --name studio-ghibil-gateway-service-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-course-service-dev`

**Dockerizing Users Service**

`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-users-service-dev .`

`docker run --name studio-ghibil-users-service-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-users-dev`

**Dockerizing Customers Service**

`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-customers-service-dev .`

`docker run --name studio-ghibil-customers-service-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-customers-dev`

**Dockerizing Courses Service**

`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-courses-service-dev .`

`docker run --name studio-ghibil-courses-service-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-courses-dev`

**Dockerizing Enrollment Service**
`docker build -f Dockerfiles/Dockerfile.Dev -t studio-ghibil-enrollment-service-dev .`

`docker run --name studio-ghibil-enrollment-service-container-dev --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-enrollment-dev`

## Setting up Docker for Production environment:

**Dockerizing Admin Frontend**


`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-admin-frontend-pro .`

`docker run --name studio-ghibil-admin-frontend-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-admin-frontend-pro`

**Dockerizing Public Frontend**


`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-public-frontend-pro .`

`docker run --name studio-ghibil-public-frontend-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-public-frontend-pro`

**Dockerizing Gateway Service**

`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-gateway-service-pro .`

`docker run --name studio-ghibil-gateway-service-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8880 studio-ghibil-course-service-pro`

**Dockerizing Users Service**

`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-users-service-pro .`

`docker run --name studio-ghibil-users-service-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-users-pro`

**Dockerizing Customers Service**

`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-customers-service-pro .`

`docker run --name studio-ghibil-customers-service-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-customers-pro`

**Dockerizing Courses Service**

`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-courses-service-pro .`

`docker run --name studio-ghibil-courses-service-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-courses-pro`

**Dockerizing Enrollment Service**
`docker build -f Dockerfiles/Dockerfile -t studio-ghibil-enrollment-service-pro .`

`docker run --name studio-ghibil-enrollment-service-container-pro --network studio-ghibil-network -d -p {{DESIRED_PORT}}:8884 studio-ghibil-course-enrollment-pro`
