# Serverless: Functions & APIs

Serverless means you don't manage any servers. You just write code, and the cloud provider runs it when an event occurs.

## 1. Functions-as-a-Service (FaaS)
Write small pieces of code (functions) that run in response to triggers like an HTTP request or a file upload.
- **AWS**: AWS Lambda.
- **Azure**: Azure Functions (Native C#/.NET support).

## 2. API Gateway
A front door for your APIs. It handles security, throttling, and routing.
- **AWS**: Amazon API Gateway.
- **Azure**: Azure API Management (APIM).

## 3. The Power of Serverless
- **No Idle Cost**: You pay $0 if no one calls your function.
- **Zero Management**: No OS updates or IIS configuration needed.
- **Auto-Scaling**: Runs 1 instance or 1,000 instances automatically based on traffic.
