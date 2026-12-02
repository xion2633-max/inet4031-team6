# Statustracker Architecture

## 1.Overview

Statustracker is a web application that is used by Harborlight Logistics 
to help plan, manage, and track operational incidencts. 

The Application has three primary components:

- Nginx: Takes care of the incoming HTTP requests. 
- Flask: Processes the application requests.
- Database: Allows storage of the application data. 

The system will run inside the Kubernetes cluster using k3d application.

## Architecture Diagram

```mermaid
flowchart TD
    A[Users / Dispatchers] --> B[k6 Load Generator]
    B --> C[Nginx Service]

    C --> D[Nginx Pod]

    D --> E[Flask Service]

    E --> F[Flask Pod 1]
    E --> G[Flask Pod 2]

    F --> H[Database Service]
    G --> H

    H --> I[Database Pod]

    J[Horizontal Pod Autoscaler] -.-> F
    J -.-> G
```

## Application Components

### Nginx

- Acts as the HTTP entry point.
- Routes requests coming to the Flask.
- Runs inside Kubernetes.

### Flask

- Handles the logic of the business applcation.
- Gathers incident submissions.
- Communicates with the database.
- Scales automatically using Kubernetes HPA.

### Database

- Stores the application records.
- Receives requests into the database from the flask.

## Kubernetes Networking

Services provide stable networking endpoints 
with communcation between application components 

## Network Policies

Network Policies must restrict communication between application components. 

- Nginx -> Flask
- Flask -> Database
- Required DNS traffic -> Cluster DNS

Any unauthorized communication should be blocked. 

Some example DNS names:

- nginx-service.namespace.svc.cluster.local
- flask-service.namespace.svc.cluster.local
- database-service.namespace.svc.cluster.local

Actual names must go through the Kubernetes cluster to be verified against. 

Success criteria: 

- Flask will automatically scale to at lease two replicas.
- Load test will generate at least 3x baseline traffic.
- Node failure should run for at least 3 minutes.
- HTTP request should fail less than 1% of the time. 

## What We Changed and Why
Our changes would include all scalability and reliability improvements while keeping the current platform so the application continues working with the existing scripts. 
The /health endpoint would return in HTTP 200 to make every pod have its own request and limits. 
This should help with the VM’s memory allocation. All credentials are kept in .env.example instead of being on git. 
Changes must be made using the pull request to ensure that the change does not break the entirety of the system. 
Using sudo is avoided to keep every team member's environment the same, restricting any major changes. Our team will continue to use our assigned ports to keep interruptions from other ports happening. 

