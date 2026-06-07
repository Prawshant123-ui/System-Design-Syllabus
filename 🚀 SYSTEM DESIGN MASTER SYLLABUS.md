## **SYSTEM DESIGN MASTER SYLLABUS (2026 READY)** 

## **Structure: Two Core Units** 

- **Unit I: HLD (High-Level Design)** 

- **Unit II: LLD (Low-Level Design)** 

## **UNIT I — HIGH LEVEL DESIGN (HLD)** 

## **Goal:** 

Design scalable, distributed systems like Instagram, Uber, YouTube, ChatGPT pipelines. Focus: architecture, scaling, trade-offs, infrastructure thinking. 

## **CHAPTER 1: SYSTEM DESIGN FUNDAMENTALS** 

## **Topics:** 

- What is System Design (real-world vs interview) 

- Monolith vs Microservices 

- Client-Server architecture 

- Horizontal vs Vertical scaling 

- CAP Theorem (Consistency, Availability, Partition Tolerance) 

- Latency vs Throughput 

- Synchronous vs Asynchronous systems 

- Load balancing basics (Round Robin, Least Connections) 

- Stateless vs Stateful systems 

## **Practice Questions:** 

- Why do we need microservices instead of monoliths? 

- What happens when a system scales from 1k to 10M users? 

- Explain CAP theorem with real-world failure scenario. 

## **CHAPTER 2: NETWORKING & COMMUNICATION** 

## **Topics:** 

- HTTP/HTTPS deep dive 

- REST vs GraphQL vs gRPC 

- WebSockets (real-time systems) 

- DNS resolution flow 

- Reverse proxy vs forward proxy 

- • API Gateway role 

- Rate limiting basics 

## **Practice Questions:** 

- When would you use WebSockets over REST? 

- How does DNS resolution affect system latency? 

- Why do companies use API gateways? 

## **CHAPTER 3: SCALING SYSTEMS** 

## **Topics:** 

- Caching strategies: 

   - Cache-aside 

   - Write-through 

   - Write-back 

- CDN (Content Delivery Network) 

- Database scaling: 

   - Sharding 

   - Replication 

- Read-heavy vs Write-heavy optimization 

- • Load balancing strategies in depth 

- Queue-based architecture 

## **Practice Questions:** 

- Design a cache system for a social media feed 

- How does sharding improve performance? 

- Why are CDNs important for global apps? 

## **CHAPTER 4: DATABASE SYSTEM DESIGN** 

## **Topics:** 

- SQL vs NoSQL trade-offs 

- ACID vs BASE 

- Indexing strategies (B-tree basics) 

- Database replication models 

- Partitioning strategies 

- Time-series databases overview 

- Choosing DB for different systems 

## **Practice Questions:** 

- When would you choose MongoDB over PostgreSQL? 

- Why is indexing both helpful and dangerous? 

- Design a database for a messaging system. 

## **CHAPTER 5: DISTRIBUTED SYSTEMS CORE** 

## **Topics:** 

- Leader election (basic concept) 

- Consensus (Paxos/Raft simplified understanding) 

- Event-driven architecture 

- Message queues (Kafka, RabbitMQ) 

- Event sourcing basics 

- Distributed locking 

- Fault tolerance & retries 

## **Practice Questions:** 

- How does Kafka improve system reliability? 

- Why is distributed locking hard? 

- Design an order processing pipeline. 

## **CHAPTER 6: LARGE SCALE SYSTEM DESIGN PATTERNS** 

## **Topics:** 

- URL shortener system design 

- Feed ranking systems 

- Notification systems 

- Search systems (basic architecture) 

- Logging and monitoring systems 

- Retry + circuit breaker pattern 

## **Practice Questions:** 

- Design a URL shortener like Bitly 

- Design a notification system (push/email/SMS) 

- How does a search engine index data? 

## **HLD UNIT FINAL PRACTICE (REAL SYSTEM DESIGN)** 

## **Problem 1:** 

Design **Instagram-like social media system** (feed, likes, comments, scaling to 100M users) 

## **Problem 2:** 

Design **Uber / Ola ride-hailing system** (real-time location, matching, pricing) 

## **Problem 3:** 

Design **YouTube system** (video upload, streaming, CDN, recommendations) 

## **UNIT II — LOW LEVEL DESIGN (LLD)** 

## **Goal:** 

Write clean, production-level backend architecture using OOP, SOLID principles, and scalable code design. 

## **CHAPTER 1: OOP & DESIGN PRINCIPLES** 

## **Topics:** 

- OOP pillars: 

   - Encapsulation 

   - Inheritance 

   - Polymorphism 

   - Abstraction 

- SOLID principles 

- DRY, KISS, YAGNI 

- Composition vs inheritance 

- Design smells 

## **Practice Questions:** 

- Why is composition preferred over inheritance? 

- Identify SOLID violations in a sample code 

- Design a payment system using OOP 

## **CHAPTER 2: DESIGN PATTERNS** 

## **Topics:** 

- Creational patterns: 

   - Singleton 

   - Factory 

   - Builder 

- Structural patterns: 

   - Adapter 

   - Decorator 

- Behavioral patterns: 

   - Observer 

   - Strategy 

   - Command 

## **Practice Questions:** 

- Design a logger using Singleton pattern 

- When would you use Strategy pattern? 

- Implement Observer pattern for notifications 

## **CHAPTER 3: API DESIGN & BACKEND STRUCTURE** 

## **Topics:** 

- RESTful API design standards 

- Pagination, filtering, sorting 

- Versioning APIs 

- Error handling structure 

- Middleware architecture 

- Express/NestJS architecture patterns 

- Authentication flows (JWT, sessions) 

## **Practice Questions:** 

- Design REST API for e-commerce system 

- How do you version APIs without breaking clients? 

- Design authentication middleware 

## **CHAPTER 4: DATABASE DESIGN (LOW LEVEL)** 

## **Topics:** 

- Schema design best practices 

- Normalization vs denormalization 

- Relationships (1-1, 1-M, M-M) 

- Index planning 

- Query optimization basics 

## **Practice Questions:** 

- Design schema for Instagram posts 

- Optimize slow SQL query 

- Normalize a messy database schema 

## **CHAPTER 5: SYSTEM COMPONENT DESIGN** 

## **Topics:** 

- Authentication system design (login, signup, refresh tokens) 

- Role-Based Access Control (RBAC) 

- File upload system (S3-like) 

- Notification microservice design 

- Background job processing (queues, workers) 

- Rate limiter implementation 

## **Practice Questions:** 

- Design a file upload system like Google Drive 

- Build RBAC system for SaaS app 

- Design a job queue system 

## **CHAPTER 6: SCALABLE BACKEND ARCHITECTURE** 

## **Topics:** 

- Clean architecture layers (controller-service-repository) 

- Dependency injection 

- Modular monolith vs microservices in backend 

- Logging & monitoring structure 

- Error resilience patterns 

## **Practice Questions:** 

- Structure a scalable Node.js backend 

- Design a microservice for payments 

- How do you prevent cascading system failures? 

## **LLD UNIT FINAL PRACTICE (REAL SYSTEM DESIGN)** 

## **Problem 1:** 

## Design **WhatsApp chat system backend (LLD)** 

- message flow 

- storage 

- delivery status 

- retries 

## **Problem 2:** 

## Design **Netflix backend LLD** 

- user profiles 

- content catalog 

- watch history 

- recommendations module structure 

## **Problem 3:** 

## Design **E-commerce backend system** 

- cart system 

- order system 

- payment integration 

- inventory management 

