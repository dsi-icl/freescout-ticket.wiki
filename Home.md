## Freescout Dockerised Setup

This repository provides a containerised deployment of **Freescout** (the open-source self-hosted Helpdesk platform) using **Docker Compose**.

It includes:
*	ticket-app: Freescout PHP + Nginx web app
* 	ticket-db: MariaDB database service
* 	ticket-db-backup: Automated database backup container

All services are configured for easy setup, SSL proxying, and persistent storage.
