# Monitoring & Observability

In distributed cloud environments, understanding why a system is failing requires more than just checking a log file.

## 1. The Three Pillars of Observability

### I. Metrics (Is it healthy?)
Numerical data points over time.
- **Examples**: CPU Usage, Memory usage, Number of 500 errors per second.
- **Goal**: Triggering **Alerts** when values cross a threshold.

### II. Logging (What happened?)
A discrete record of an event at a point in time.
- **Examples**: "User Abhinav logged in," "NullReferenceException in PaymentController.cs."
- **Goal**: Retrospective analysis once an error occurs.
- **Cloud Tools**: **CloudWatch Logs** (AWS), **Azure Monitor / Log Analytics**.

### III. Tracing (Where is the bottleneck?)
Following a single request as it travels through multiple services (API -> Redis -> Database).
- **Goal**: Finding exactly which service is causing slowness.
- **Examples**: AWS X-Ray, Azure Application Insights.

## 2. Application Insights (The .NET Way)
For a .NET developer, **Azure Application Insights** is the primary tool. 
- It automatically tracks exceptions.
- It maps the relationships between your APIs (Service Map).
- It tells you exactly how long your SQL queries are taking.

## 3. Reactive vs Proactive
- **Monitoring (Reactive)**: "Tell me when it breaks."
- **Observability (Proactive)**: "Help me understand *why* it is acting this way under load."
