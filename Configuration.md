
This guide provides a comprehensive overview of the Docker Compose setup for deploying the FreeScout helpdesk application. This configuration is designed for a production environment, emphasising security and data persistence.## Docker Compose Overview

## 1. Prerequisites

You should ensure the host server are installed with the correct modules and correctly configured with the following:

* Docker Engine: The containerisation platform.

* Docker Compose: The tool for defining and running multi-container Docker applications.

* A configured DNS A record: Your domain (e.g., support.dsi.ic.ac.uk) should point to your server's public IP address.

* A Load Balancer: There are load balancers managing traffic from the outside so the float IP should be configured in the load balancer for the external traffic to hit the correct server.

| Service | Description | Ports | Persistent Volumes |
|----------|--------------|--------|---------------------|
| `ticket-app` | Freescout web + PHP application | `80:80` | `./data`, `./Modules`, `./logs` |
| `ticket-db` | MariaDB database | _internal only_ | `./db` |
| `ticket-db-backup` | Periodic database backup | _N/A_ | `./dbbackup` |

---

## 2. Mounted Volumes

| Host Path | Container Path | Purpose |
|------------|----------------|----------|
| `./data` | `/data` | Application data & cache |
| `./Modules` | `/assets/modules` | Custom Freescout modules (e.g. Custom LDAP Integration)|
| `./logs` | `/www/logs` | Freescout application logs |
| `./nginx.config` | `/etc/nginx/sites.available/freescout.conf` | Custom Nginx configuration: It listens for unencrypted HTTP from the load balancer, correctly identify the user's IP, and instruct the backend PHP application that the original connection was secure (HTTPS), preventing redirection loop or mixed content errors. |
| `./db` | `/var/lib/mysql` | MariaDB persistent storage |
| `./dbbackup` | `/backup` | Database backup destination |

---

## 3. Environment Variables

| Variable | Description |
|-----------|--------------|
| `DB_HOST` | Hostname of the database service (usually `ticket-db`) |
| `DB_NAME` | Name of the Freescout database |
| `DB_USER` | Username used to connect to the database |
| `DB_PASS` | Password for the database user |
| `ROOT_PASS` | Root password for MariaDB |
| `SITE_URL` | Public URL where Freescout is hosted |
| `ADMIN_EMAIL` | Initial administrator account email |
| `ADMIN_PASS` | Initial administrator account password |
| `TIMEZONE` | Timezone setting for PHP and Freescout (e.g. `Europe/London`) |
| `ENABLE_SSL_PROXY` | Enables reverse proxy SSL mode (set to `TRUE` if behind a proxy) |
| `DISPLAY_ERRORS` | Display PHP errors in browser (set `FALSE` for production) |

---