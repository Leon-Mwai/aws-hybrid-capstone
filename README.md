# AWS Hybrid Cloud-Native Capstone

## Project Overview

This project demonstrates a hybrid cloud-native architecture on AWS combining containerization, serverless computing, infrastructure as code, and observability.

It includes:
- A containerized web application deployed on Amazon ECS Fargate
- A serverless REST API using AWS Lambda and API Gateway
- Infrastructure provisioning using AWS CloudFormation
- Monitoring and logging using Amazon CloudWatch

---

## Architecture

User → ECS Fargate Web Application → API Gateway (POST /submit) → AWS Lambda → Amazon CloudWatch

---

## AWS Services Used

- Amazon ECS (Fargate)
- Amazon ECR
- AWS Lambda
- Amazon API Gateway
- Amazon CloudWatch
- AWS CloudFormation

---

## Project Structure

aws-hybrid-capstone/
├── infrastructure.yml
├── webapp/
│   ├── Dockerfile
│   └── index.html
├── lambda-api/
│   └── index.js
└── README.md

---

## Containerized Web Application

A Docker-based web application is deployed using Amazon ECS Fargate. The Docker image is built locally, pushed to Amazon ECR, and deployed using AWS CloudFormation.

---

## Serverless API

A Lambda function processes incoming JSON requests and returns a structured response.

API Gateway exposes a POST endpoint:

POST /submit

Endpoint:
https://ixxsbvn3ci.execute-api.us-east-1.amazonaws.com/prod/submit

Example request:

curl -X POST \
https://ixxsbvn3ci.execute-api.us-east-1.amazonaws.com/prod/submit \
-H "Content-Type: application/json" \
-d '{"name":"Leon","course":"AWS Capstone"}'

Example response:

{
  "message": "Data successfully received and logged!",
  "id": "16mo1jc2"
}

---

## Observability

CloudWatch is used to monitor Lambda function logs and metrics. A log group is created for the function and metrics such as invocations and errors are tracked.

---

## Summary

This project demonstrates an end-to-end AWS-based hybrid architecture integrating containers, serverless computing, infrastructure as code, and observability.
https://ixxsbvn3ci.execute-api.us-east-1.amazonaws.com/prod/submit \
-H "Content-Type: application/json" \
-d '{"name":"Leon","course":"AWS Capstone"}'
