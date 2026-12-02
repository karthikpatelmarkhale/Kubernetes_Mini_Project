# Kubernetes Voting Application

## Project Overview

In this project, I deployed a sample Voting Application on Kubernetes using multiple Pods and Services.

The application allows users to vote through the voting app and view the results through the result app. Redis is used to temporarily store the votes, PostgreSQL is used as the database, and a worker application processes the votes and updates the database.

The main objective of this project was to understand how different application components communicate with each other inside a Kubernetes cluster using Services.

## Architecture

The project consists of five main components:

1. **Voting App:** Provides the interface where users can submit their votes.
2. **Redis:** Temporarily stores the votes submitted by users. It uses port `6379`.
3. **Worker:** Reads votes from Redis and processes them before storing them in the database.
4. **PostgreSQL:** Stores the processed voting data. It uses port `5432`.
5. **Result App:** Displays the voting results to users.

## Kubernetes Components Used

- **Pods:** Created separate Pods for the voting app, result app, Redis, PostgreSQL, and worker.
- **ClusterIP Services:** Created internal Services for Redis and the database so that other application components can communicate with them inside the cluster.
- **NodePort Services:** Created Services for the voting app and result app to allow users to access the applications from outside the Kubernetes cluster.

## Application Workflow

1. Users access the Voting App and submit their votes.
2. The Voting App sends the votes to Redis.
3. The Worker application reads the votes from Redis.
4. The Worker processes the votes and stores the data in PostgreSQL.
5. The Result App connects to the database and displays the voting results.

## Implementation Steps

1. Created Kubernetes Deployments and Pods for all five application components.
2. Created ClusterIP Services for Redis and PostgreSQL.
3. Created NodePort Services for the Voting App and Result App.
4. Configured communication between the application components using Kubernetes Services.
5. Verified the application by accessing the voting and result interfaces.

## Technologies Used

- Kubernetes
- Docker
- YAML
- Redis
- PostgreSQL
- Linux

## What I Learned

Through this project, I got hands-on experience with:

- Creating and managing Kubernetes Pods and Deployments.
- Exposing applications using NodePort Services.
- Understanding ClusterIP Services and internal communication.
- Connecting multiple application components inside a Kubernetes cluster.
- Understanding how a multi-tier application works on Kubernetes.
- Deploying and managing containerized applications.
