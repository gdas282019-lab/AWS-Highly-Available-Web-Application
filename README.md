# EchoForm — Highly Available LAMP Web Application on AWS

![AWS](https://img.shields.io/badge/Cloud-AWS-FF9900) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420) ![PHP](https://img.shields.io/badge/PHP-Application-777BB4) ![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1)

## Project overview

EchoForm is a cloud-based contact form deployed during a DataSpace Academy group project. Two EC2 application servers in separate Availability Zones share a private MySQL database. An Application Load Balancer (ALB) distributes HTTP traffic, while Amazon Route 53 provides custom-domain DNS resolution.

## Architecture

![AWS architecture](images/architecture.png)

**Request flow:** User → Route 53 DNS resolution → ALB → healthy EC2 application server → private MySQL database.

## Technology stack

| Component | Technology |
|---|---|
| Cloud | AWS EC2, VPC, ALB, Route 53 |
| Operating system | Ubuntu 24.04 LTS |
| Web server | Apache2 |
| Application | PHP, MySQLi, HTML |
| Database | MySQL 8.0 |
| Remote access | SSH, MobaXterm |

## Deployment procedure

### 1. Network infrastructure

Create `echoform-vpc` with CIDR `10.0.0.0/16` in `ap-south-1`.

| Subnet | Availability Zone | CIDR |
|---|---|---|
| Public A | ap-south-1a | 10.0.1.0/24 |
| Public B | ap-south-1b | 10.0.2.0/24 |
| Private | ap-south-1a | 10.0.3.0/24 |

![VPC creation](images/vpc.png)

![Public subnet A](images/public-subnet-a.png)
![Public subnet B](images/public-subnet-b.png)
![Private subnet](images/private-subnet.png)

Associate public route tables with the Internet Gateway and the private route table with a NAT Gateway in a public subnet. Both use a default route of `0.0.0.0/0`.

![Public route](images/public-route.png)
![Private route](images/private-route.png)
![VPC resource map](images/resource-map.png)

### 2. Security groups and EC2

- ALB: inbound HTTP/HTTPS from the internet as required.
- Application servers: HTTP/HTTPS and restricted administrative SSH access.
- Database: MySQL TCP 3306 from the application security group; restricted SSH from the jump host for administration.

Launch `appserver1`, `appserver2` and `databaseserver` in Public A, Public B and Private respectively. Each uses Ubuntu 24.04 LTS and 10 GB gp3 storage. The report used an application server as an SSH jump host to reach the private database.

### 3. MySQL configuration

```bash
sudo apt update
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Set `bind-address = 0.0.0.0` within the protected private subnet, then run:

```bash
sudo systemctl restart mysql
sudo mysql
```

```sql
CREATE DATABASE appdb;
USE appdb;
CREATE TABLE contact_submissions (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL,
  message TEXT NOT NULL,
  source_instance VARCHAR(50) NOT NULL,
  created_at DATETIME NOT NULL
);
CREATE USER 'gdas1'@'10.0.1.246' IDENTIFIED BY '<STRONG_PASSWORD_1>';
CREATE USER 'gdas2'@'10.0.2.26' IDENTIFIED BY '<STRONG_PASSWORD_2>';
GRANT SELECT, INSERT, UPDATE ON appdb.* TO 'gdas1'@'10.0.1.246';
GRANT SELECT, INSERT, UPDATE ON appdb.* TO 'gdas2'@'10.0.2.26';
FLUSH PRIVILEGES;
```

Replace the example addresses and password placeholders with deployment-specific values.

```bash
sudo apt install -y net-tools
sudo netstat -plnt | grep 3306
```

![MySQL listener](images/mysql-listener.png)

### 4. Application deployment

On both application servers:

```bash
sudo apt update
sudo apt install -y apache2 php php-mysqli php-curl libapache2-mod-php mysql-client-core-8.0
sudo systemctl enable --now apache2
```

Upload and extract `app1.zip` and `app2.zip` on their respective servers. Deploy the following files to `/var/www/html/`:

```text
index.html
db_config.php
submit.php
health.php
```

Configure `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` and `DB_PASS` in `db_config.php`. Use the private database address and the appropriate per-server account. Restart Apache with `sudo systemctl restart apache2`.

![Application layout](images/app-layout-a.png)

### 5. Application Load Balancer

Create an instance target group using HTTP port 80, register both application servers and configure `/health.php` as the health check path. Configure an internet-facing ALB across both public subnets and forward HTTP requests to the target group.

![Target group configuration](images/target-group-a.png)
![Health check configuration](images/target-group-b.png)
![Registered targets](images/registered-targets.png)

### 6. Route 53 DNS

Create a public hosted zone for the registered domain `sudosu.shop`. Create an alias A record pointing to the ALB in `ap-south-1`, then update the registrar nameservers to those assigned by Route 53.

## Testing and results

| Test | Reported result |
|---|---|
| Contact form on both servers | Successful submissions |
| Shared MySQL database | Records from both servers persisted |
| ALB health checks | Healthy targets reported |
| Custom domain | Application accessible during testing |
| Traffic distribution | Both application servers observed serving requests |

![Contact form](images/contact-form.png)
![Custom domain verification](images/domain-verification.png)

Database verification command:

```sql
SELECT * FROM contact_submissions;
```

## Security and limitations

The application tier has redundancy across two Availability Zones, but the single MySQL server remains a single point of failure. A deliberate server-outage test is not documented. HTTPS termination, Auto Scaling, managed database replication and stronger secret management are recommended future improvements. Restrict application HTTP access to the ALB after direct testing and avoid storing private keys or passwords in GitHub. Review screenshots for infrastructure identifiers before publishing.

The report documented HTTP access at `sudosu.shop`; current availability has not been verified. Application source archives were not supplied with the report and are not included in this documentation package.

## Contributors

Gourab Das · Rahul Sasmal · Animesh Pati · Sohag Hossain · Suman Maji

**Institution:** DataSpace Academy

## Conclusion

The project demonstrates AWS networking, Linux administration, LAMP deployment, private database connectivity, load balancing and DNS configuration through a working multi-server application deployment.
