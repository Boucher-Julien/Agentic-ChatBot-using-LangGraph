# Agentic-Chatbot-APP-CICD-Deployment-with-Github-Actions-on-AWS

### Description: About the deployment

1. Build docker image of the source code
2. Push your docker image to docker hub
3. Launch your EC2
4. Pull your image from docker hub in EC2
5. Launch your docker image in EC2

## 1. Login to AWS console.

## 2. Create IAM user for deployment

Policy:

1. AmazonEC2FullAccess

## 3. Create EC2 machine (Ubuntu)

## 4. Open EC2 and install docker in EC2 machine

```bash
# optional
sudo apt-get update -y
sudo apt-get upgrade

# install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
```

**Note:** do the port mapping to this port: `8501`

## 5. Configure EC2 as self-hosted runner

Settings > Actions > Runners > New self-hosted runner > choose OS > then run the commands one by one

## 6. How to add secret keys to GitHub Actions

```
REGISTRY=docker.io
DOCKER_USERNAME=your-dockerhub-username
DOCKER_PASSWORD=your-dockerhub-access-token
IMAGE_NAME=agentic-chatbot

AWS_ACCESS_KEY_ID=your-aws-access-key
AWS_SECRET_ACCESS_KEY=your-aws-secret-key
AWS_REGION=us-east-1

GROQ_API_KEY=your-groq-api-key
GOOGLE_API_KEY=your-google-api-key
TAVILY_API_KEY=your-tavily-api-key
OPENWEATHER_API_KEY=your-openweather-api-key
ALPHAVANTAGE_API_KEY=your-alphavantage-api-key

LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
LANGSMITH_API_KEY=your-langsmith-api-key
LANGSMITH_PROJECT=agentic-chatbot-project
```
