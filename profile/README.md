# Distributed Systems

## Overview

This organization contains projects focused on fundamental distributed systems problems and patterns. Each repository implements a simplified version of a core distributed system component to explore tradeoffs around consistency, availability, scalability, and fault tolerance.

The goal is to build intuition for how real-world systems behave under concurrency, partial failure, and network constraints.

---

## Purpose

This organization exists to:

- Understand core distributed systems building blocks
- Explore consistency, availability, and partition tolerance tradeoffs
- Learn how real systems handle failure and concurrency
- Build simplified versions of production-grade infrastructure components
- Develop system design intuition for backend engineering roles

---

## Repositories

### Job Scheduler

Implements a distributed task scheduling system that assigns and executes jobs across workers while handling retries, failures, and execution timing.

---

### Distributed Lock

Explores coordination primitives for ensuring mutual exclusion across multiple services or nodes in a distributed environment.

---

### Rate Limiter

Implements request throttling strategies to control traffic, protect services, and enforce usage limits under distributed load.

---

### Message Queue

Explores asynchronous communication between services using queue-based messaging for decoupling producers and consumers.

---

### Distributed Cache

Implements a caching layer designed for distributed environments, focusing on consistency, eviction strategies, and performance optimization.

---

### URL Shortener

Builds a scalable system for generating and resolving shortened URLs, exploring hashing strategies, storage design, and read/write scaling.

---

## Engineering Principles

Projects in this organization emphasize:

- Handling partial failure scenarios
- Dealing with concurrency and race conditions
- Tradeoffs between consistency and availability
- Horizontal scalability
- System reliability and fault tolerance
- Simplified versions of production systems

---

## Integration Ideas

- Backend Engineering services (event-driven communication)
- Database systems (storage and consistency layer)
- Cloud infrastructure (deployment and scaling)
- Monitoring systems (observability of distributed behavior)

---

## Status

🟡 Planned
```
