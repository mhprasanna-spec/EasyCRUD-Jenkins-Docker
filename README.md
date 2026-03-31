# 🚀 EasyCRUD Dockerized Project with CI/CD (Jenkins + Docker + MariaDB + AWS)

This project demonstrates a **complete CI/CD pipeline** using:

* Jenkins (Automation)
* Docker (Containerization)
* MariaDB (Database)
* AWS EC2 (Deployment)

---

# 📌 Project Overview

This pipeline automates:

1. Clone code from GitHub
2. Build Docker images (Frontend + Backend)
3. Push images to Docker Hub
4. Deploy containers on AWS EC2
5. Connect application with MariaDB database

---

# 🛠️ Tech Stack

* Jenkins
* Docker
* MariaDB
* AWS EC2
* GitHub

---

# 📂 Project Structure

```bash
EasyCRUD/
│
├── frontend/
│   └── Dockerfile
│
├── backend/
│   └── Dockerfile
│
├── Jenkinsfile
└── README.md
```

---

# ✅ Prerequisites

* AWS EC2 instance (Ubuntu recommended)
* Open ports in Security Group:

  * 22 (SSH)
  * 80 (Frontend)
  * 8081 (Backend)
  * 3306 (MariaDB)
* Docker Hub account
* Jenkins installed

---

# ⚡ Installation Steps

## 1️⃣ Install Java (Required for Jenkins)

```bash
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version
```

---

## 2️⃣ Install Jenkins

```bash
wget -O /etc/apt/keyrings/jenkins-keyring.asc \
https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
/etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install jenkins -y
```

### 🔧 Change Jenkins Port (Optional)

```bash
sudo nano /lib/systemd/system/jenkins.service
# Change 8080 → 8081
sudo systemctl daemon-reexec
sudo systemctl restart jenkins
```

---

## 3️⃣ Install Docker

```bash
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
```

### Add Jenkins User to Docker Group

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

---

## 4️⃣ Grant Jenkins Sudo Access (Optional)

```bash
sudo visudo
```

Add:

```bash
jenkins ALL=(ALL) NOPASSWD: ALL
```

---

## 5️⃣ Install MariaDB

```bash
sudo apt install mariadb-server -y
sudo systemctl start mariadb
sudo mysql_secure_installation
```

---

# 🗄️ Database Setup

```sql
CREATE DATABASE student_db;
CREATE USER 'appuser'@'%' IDENTIFIED BY 'StrongPassword123';
GRANT ALL PRIVILEGES ON student_db.* TO 'appuser'@'%';
FLUSH PRIVILEGES;
```

⚠️ Avoid using `root` remotely in production.

---

# ⚙️ Application Configuration

## Backend (`application.properties`)

```properties
server.port=8081
spring.datasource.url=jdbc:mysql://<EC2-IP>:3306/student_db
spring.datasource.username=appuser
spring.datasource.password=StrongPassword123
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MariaDBDialect
```

---

## Frontend (`.env`)

```bash
VITE_API_URL="http://<EC2-IP>:8081/api"
```

---

# 🔐 Jenkins Credentials Setup

Go to:

**Jenkins → Manage Jenkins → Credentials**

Add:

* ID: `dockerhub-cred`
* Type: Username & Password
* Username: your DockerHub username
* Password: DockerHub password/token

---

# ⚙️ Jenkins Pipeline (Fixed & Corrected)

```groovy
pipeline {
    agent any

    environment {
        DOCKER_USER = "your-dockerhub-username"
        FRONTEND_IMAGE = "${DOCKER_USER}/easycrud:frontend"
        BACKEND_IMAGE = "${DOCKER_USER}/easycrud:backend"
    }

    stages {

        stage('Clone Repo') {
            steps {
                git url: "https://github.com/YOUR-REPO.git", branch: "main"
            }
        }

        stage('Build Images') {
            steps {
                sh "docker build -t $FRONTEND_IMAGE ./frontend"
                sh "docker build -t $BACKEND_IMAGE ./backend"
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {
                    sh "echo $PASSWORD | docker login -u $USERNAME --password-stdin"
                }
            }
        }

        stage('Push Images') {
            steps {
                sh "docker push $FRONTEND_IMAGE"
                sh "docker push $BACKEND_IMAGE"
            }
        }

        stage('Deploy Containers') {
            steps {
                sh '''
                docker rm -f easycrud-frontend || true
                docker rm -f easycrud-backend || true

                docker run -d -p 80:80 --name easycrud-frontend $FRONTEND_IMAGE
                docker run -d -p 8081:8081 --name easycrud-backend $BACKEND_IMAGE
                '''
            }
        }
    }
}
```

---

# 🧹 Docker Cleanup (Optional)

```bash
docker system prune -a -f
```

---

# 🌐 Application Access

* Frontend → http://<EC2-IP>
* Backend → http://<EC2-IP>:8081

---

# ⚠️ Important Notes

* Do NOT expose database publicly in production
* Use environment variables or secrets for passwords
* Always use non-root DB users
* Ensure Docker is running before pipeline execution

---

# 🚀 Future Enhancements

* Kubernetes deployment (EKS)
* CI/CD with GitHub Webhooks
* Load Balancer (AWS ALB)
* HTTPS using Nginx + SSL
* Monitoring (Prometheus + Grafana)

---

# 👨‍💻 Author

Prasanna

---

# ⭐ Support

If you found this helpful, give it a ⭐ on GitHub!
