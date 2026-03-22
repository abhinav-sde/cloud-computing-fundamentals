# Messaging & Integration

In modern cloud architecture, services shouldn't talk directly to each other (tight coupling). Instead, they use a "Message Broker."

## 1. Queues (One-to-One)
Used to decouple a sender and a receiver.
- **AWS**: Amazon SQS (Simple Queue Service).
- **Azure**: Azure Service Bus / Storage Queues.
- **Scenario**: A user uploads a video. The .NET Web API puts a message in the queue "VideoID: 123". A separate worker process pulls the message and starts the heavy encoding. The Web API is free to handle the next user immediately.

## 2. Pub/Sub (One-to-Many)
Used to notify multiple services that an event happened.
- **AWS**: Amazon SNS (Simple Notification Service).
- **Azure**: Azure Event Grid / Event Hubs.
- **Scenario**: A "NewOrder" event occurs. SNS sends a notification to the **Shipping Service**, the **Email Service**, and the **Analytics Service** simultaneously.

## 3. Async Patterns for .NET
Using `messaging` allows you to build highly resilient apps. If the "Email Service" is down, the message stays in the queue until the service comes back online. Nothing is lost.
