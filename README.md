# Dockerizing a Nginx Web App 🐳

Serving a complete web app using Nginx inside a Docker container.

## Requirements
- Docker installed on your machine

## Steps

**1. Clone this project**
git clone https://github.com/adhilmr/Dockerizing-an-NginxWeb-Server.git
cd Dockerizing-an-NginxWeb-Server

**2. Build the image**
docker build -t my-nginx-app .

**3. Run the container**
docker run -p 8080:80 my-nginx-app

**4. Open your browser**
http://localhost:8080

That's it! 🎉

## Project Structure
Dockerizing-an-NginxWeb-Server/
│
├── Dockerfile
└── myapp/
    ├── index.html
   
## How it works
| Step | What happens |
|------|-------------|
| `FROM ubuntu:latest` | Grabs a fresh Ubuntu system |
| `RUN apt-get upgrade` | Updates all packages |
| `RUN apt-get install nginx` | Installs Nginx |
| `COPY myapp /var/www/html` | Copies web app into container |
| `EXPOSE 8080` | Notes that port 8080 is used |
| `CMD nginx -g daemon off` | Starts Nginx in foreground |

## Built with
- Ubuntu
- Nginx
- Docker
