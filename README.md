📌 Overview

This repository describes the backend architecture I implemented as part of a microservices-based SaaS platform.
The system managed multiple enterprise domains:

Security

Learning

Finance

Entities

Scheduling

Messaging

Medical (pill management, events, activities)

Each microservice ran independently with its own MySQL database, deployed in containers, and communicated through Kafka.

🧰 Tech Stack

Node.js

NestJS + Express adapters

TypeScript

NX Monorepo

MySQL (per service)

Kafka (event-driven messaging)

Docker & ECS Fargate

JWT / RBAC

🗺️ High-Level Microservices Diagram (ASCII)
                ┌──────────────────┐
                │   API Gateway*   │
                └───────┬──────────┘
                        │
      ┌─────────────────┼─────────────────┐
      │                 │                 │
┌─────▼─────┐    ┌─────▼─────┐    ┌──────▼───────┐
│ Security  │    │ Entities  │    │  Finance     │
└─────┬─────┘    └─────┬─────┘    └──────┬───────┘
      │                │                 │
      │                │                 │
      ▼                ▼                 ▼
   MySQL DB        MySQL DB          MySQL DB
      │                │                 │
      └──────┬─────────┴──────────┬──────┘
             │                    │
             ▼                    ▼
          ┌─────────────────────────────┐
          │            Kafka             │
          │  Topics, Consumers, Events   │
          └─────────────────────────────┘

*If API Gateway didn’t exist, clients accessed each service through internal routing/ALB.


🧩 Microservices Implemented
🔐 1. Security Service

Authentication & authorization (JWT)

Role-based access control

Password recovery & MFA

Session lifecycle & refresh tokens

Topics:

user.created

user.updated

roles.assigned

🏢 2. Entities Service

Company/organization structures

Departments, roles, and assignments

Audit logs for entity changes

Topics:

entity.created

entity.updated

💸 3. Finance Service

Transactions

Budgeting

Invoice management

Payment events

Topics:

invoice.created

transaction.completed

📚 4. Learning Service

Course creation

Lessons, quizzes, progress tracking

Topics:

lesson.completed

course.assigned

🕒 5. Scheduling Service

Cron-based job scheduling

Reminders and automated tasks

Event notifications to messaging and medical services

Topics:

schedule.triggered

💬 6. Messaging Service

Internal messaging

Notifications & broadcasts

Event-driven email/SMS triggers (integrated with AWS Lambda layer)

Topics:

message.sent

notification.requested

🩺 7. Medical Service

Modules:

Pillbox (medication reminders)

Activities & daily events

Health history tracking
Topics:

pill.reminder

activity.completed

🗄️ Data Architecture

One MySQL database per microservice (true microservice boundary)

Participated actively in database schema design

Followed:

Domain-driven design

Normalization

Index strategies

Soft delete

Audit logs

📨 Event-Driven Communication with Kafka

Kafka used as the backbone for inter-service events

Topics per domain

Retry strategies

Dead-letter topics

Consumer groups for scaling

Guaranteed ordering for selected topics

Used events like:

user.created → triggers profile setup

schedule.triggered → triggers medical/messaging flows

🚀 Development Workflow

Monorepo architecture using NX

Shared libraries:

DTOs

Interfaces

Auth utilities

Kafka helpers

Local dev using Docker Compose + Kafka

Pre-commit hooks for linting & formatting

🔧 Deployment Workflow

Packaged as Docker images

Stored in ECR

Deployed via CodePipeline → ECS Fargate

Per-service health checks and autoscaling

Rolling or blue/green deployments

🧱 Patterns Used

Strategy Pattern (email providers)

Observer Pattern (logging & metrics)

Event-Driven Architecture

SOLID principles

DTO validation

Dependency Injection (NestJS)

Graceful Shutdown for Kafka consumers

👨‍💻 My Role & Responsibilities

Designed and implemented microservices in NestJS/Express

Built schemas and participated in DB architectural decisions

Implemented Kafka consumers/producers

Created shared Nx libraries

Worked closely with infrastructure team on containerization & deployment

Reviewed code and contributed to technical documentation

Supported production releases and debugging
