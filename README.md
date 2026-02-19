# TODO List Application - Helm Chart

This project implements a full-stack TODO List application on Kubernetes using Helm. It was developed by Roy Kalfon as part of the Final Project for the Kubernetes course.

## Architecture
The application consists of three main components:
- Frontend: A web interface for managing tasks.
- Backend (API): Handles the logic and communication between the UI and the database.
- Database: MariaDB implemented as a StatefulSet with a Persistent Volume Claim for data persistence.

## Prerequisites
- Kubernetes Cluster (Docker Desktop / Minikube / K3s)
- Helm 3.x installed
- Kubectl configured

## Installation

To install the chart with a custom root password for the database:

```bash
helm install my-todo . --set secret.rootPassword=password123