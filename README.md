# CloudLaunch – TXON Task 04

A containerized Python Flask web application deployed on AWS using Docker, Amazon ECR, and Amazon ECS Express Mode.

## Project Overview

CloudLaunch is a responsive web application built using Python Flask. It is packaged into a Docker container, stored in Amazon ECR, and deployed using Amazon ECS Express Mode.

## Technologies Used

- Python 3.12
- Flask
- Docker
- Amazon ECR
- Amazon ECS Express Mode
- AWS Fargate
- Application Load Balancer
- Amazon CloudWatch

## AWS Architecture

1. Develop the Flask application.
2. Build a Docker image.
3. Test the Docker container locally.
4. Push the image to Amazon ECR.
5. Deploy the image using Amazon ECS Express Mode.
6. Access the application through a public HTTPS endpoint.

## Project Structure

```text
TXON_04/
├── app.py
├── Dockerfile
├── requirements.txt
└── templates/
    └── index.html
```

## Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Flask application:

```bash
python app.py
```

Open:

`http://localhost:5000`

## Run Using Docker

Build the image:

```bash
docker build -t txon-task-04 .
```

Run the container:

```bash
docker run -p 5000:5000 txon-task-04
```

## Health Check

Endpoint:

`/health`

Expected response:

```json
{
  "status": "healthy"
}
```

## AWS Deployment

- Container Registry: Amazon ECR
- Container Platform: Amazon ECS Express Mode
- Compute: AWS Fargate
- Load Balancing: Application Load Balancer
- Monitoring: Amazon CloudWatch
- Public Access: HTTPS

## Live Application

[Open CloudLaunch](https://tx-5eba8f016f6741438e41867ce2bce5fb.ecs.ap-south-1.on.aws/)

**Note:** The live endpoint is temporary and may become unavailable after AWS resources are cleaned up.

## Internship

Completed as part of the TXON Cloud Computing Internship – Task 04.

## Author

Avadhut Pise

GitHub: [avadhutpise80](https://github.com/avadhutpise80)