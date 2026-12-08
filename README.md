# System Design: A Complete 4-Step Approach

> A practical guide to designing scalable, reliable, secure, and maintainable software systems, from requirements to technology decisions.

## Table of Contents

1. [What Is System Design?](#1-what-is-system-design)
2. [The Four-Step Process](#2-the-four-step-system-design-process)
3. [Step 1: Requirements and Scope](#3-step-1-understand-the-problem-and-define-the-scope)
4. [Step 2: Scale and Bottlenecks](#4-step-2-estimate-scale-and-identify-bottlenecks)
5. [Step 3: High-Level Design](#5-step-3-high-level-design-services-apis-and-communication)
6. [Step 4: Technology and Infrastructure](#6-step-4-make-strategic-technology-and-infrastructure-decisions)
7. [Cross-Cutting Architectural Concerns](#7-cross-cutting-architectural-considerations)
8. [Worked Example: URL Shortener](#8-worked-example-url-shortening-platform)
9. [System Design Interview Approach](#9-how-to-explain-system-design-in-an-interview)
10. [Final Checklist and Takeaways](#10-final-checklist-and-key-takeaways)

---

## 1. What Is System Design?

System design defines the architecture, components, data flow, interfaces, and infrastructure required to satisfy business and technical requirements. The goal is not merely to make an application work today, but to ensure it remains usable and supportable as workloads and business needs change.

### 1.1 Key objectives

- **Scalability:** Handle growth in users, requests, or data without unacceptable performance degradation. An e-commerce site should cope with sales-event spikes.
- **Reliability:** Operate correctly and recover from failures. If one application instance fails, healthy instances should continue serving requests.
- **Performance:** Deliver acceptable latency, throughput, and resource utilization. Define measurable targets rather than simply saying “fast.”
- **Maintainability:** Make it practical to modify, test, troubleshoot, and extend the system without widespread changes.
- **Security:** Protect identities, data, operations, and service availability against unauthorized access and attacks.
- **Cost efficiency:** Meet objectives without adding infrastructure or operational complexity that the business does not need.

### 1.2 Architectural trade-offs

There is no universally perfect architecture. Every option has advantages and costs.

| Decision | Benefits | Trade-offs |
| --- | --- | --- |
| Monolith | Simple development and deployment | Independent component scaling is harder |
| Microservices | Independent deployment and scaling | Distributed operations and debugging are more complex |
| Relational database | Transactions, relationships, mature querying | Some horizontal scaling approaches require extra design |
| NoSQL database | Models and scaling suited to particular access patterns | Consistency and transaction behavior vary by product |
| Caching | Lower latency and database load | Stale values and invalidation complexity |
| Asynchronous messaging | Decoupling and workload buffering | Eventual consistency, retries, and ordering issues |

**Architect's perspective:** Start with the simplest solution that meets known requirements. Introduce complexity when its benefits justify its cost.

---

## 2. The Four-Step System Design Process

1. **Understand the problem and define scope.** Clarify what the system must do and the constraints under which it operates.
2. **Estimate scale and identify bottlenecks.** Use workload assumptions to guide capacity and scaling decisions.
3. **Create the high-level design.** Define major components, APIs, data ownership, and communication.
4. **Make strategic technology and infrastructure decisions.** Select databases, caches, deployment models, and resilience controls based on the requirements.

These steps are iterative: a technology choice may expose a constraint that requires revisiting an earlier design assumption.

---

## 3. Step 1: Understand the Problem and Define the Scope

Before selecting databases or drawing services, clarify the business problem, users, critical workflows, and measurable outcomes.

### 3.1 Functional requirements: What should the system do?

Functional requirements describe supported behaviors. For a URL shortening platform:

1. Accept a long URL and create a short link.
2. Redirect a short link to the original destination.
3. Support optional custom aliases and expiration dates.
4. Track redirects and expose analytics to authorized users.
5. Allow owners to manage their links.

For each requirement, ask:

- What input and output are expected?
- What validations and business rules apply?
- What data is stored and who owns it?
- What happens on invalid input, duplicate requests, or failure?
- Is the feature mandatory for the first release?

**Example design question:** How will short codes be generated? Options include database IDs encoded as Base62, random identifiers with collision detection, or distributed ID generation. Each has different complexity and coordination requirements.

### 3.2 Non-functional requirements: How well should it operate?

#### Performance

Specify measurable targets such as p95 redirect latency below 100 ms at an agreed load. This is an illustrative target, not a universal standard.

- **Latency:** Time taken to respond to a request.
- **Throughput:** Number of requests processed per second.
- **Utilization:** CPU, memory, storage, and network consumption.

#### Scalability

Estimate expected users, traffic growth, read/write ratio, and peak load. Decide which components may need to scale independently.

#### Availability

Set an availability objective appropriate to the business.

| Target | Approximate annual downtime |
| --- | --- |
| 99% | 3.65 days |
| 99.9% | 8.76 hours |
| 99.99% | 52.56 minutes |
| 99.999% | 5.26 minutes |

These figures are mathematical equivalents over a full year, not operational guarantees.

#### Reliability

Define behavior during partial failures: database outages, network timeouts, duplicate requests, failed dependencies, and recovery.

#### Security

Capture authentication, authorization, encryption, auditability, API protection, and data handling requirements early.

#### Maintainability and observability

Plan logging, metrics, tracing, deployment automation, modularity, and troubleshooting capabilities.

### 3.3 Constraints

- **Business:** Budget, delivery dates, staffing, and priorities.
- **Technical:** Existing platforms, legacy integrations, cloud provider, team expertise, and supported languages.
- **Regulatory:** Privacy, retention, residency, and industry-specific obligations.

For example, if a team already runs .NET, SQL Server, and Azure successfully, introducing a completely new stack needs a clear justification.

### 3.4 Step 1 deliverables

- Functional requirements and prioritized workflows.
- Non-functional requirements with measurable targets.
- Assumptions, constraints, and exclusions.
- System boundaries and external dependencies.
- Success criteria and unresolved questions.

> **Key takeaway:** Understand the problem before designing the solution.

---

## 4. Step 2: Estimate Scale and Identify Bottlenecks

Capacity estimates are not predictions of the future. They are explicit assumptions that help avoid both under-design and unnecessary over-engineering.

### 4.1 Traffic estimation

Useful measures include daily/monthly active users, average requests per second (RPS), peak RPS, traffic distribution, read/write ratio, and growth rate.

**Illustrative URL shortener assumptions:**

- 10 million redirects per day.
- 1 million new short URLs per day.
- Peak traffic is five times average traffic.

```text
Average redirect RPS = 10,000,000 / 86,400 ≈ 116
Average creation RPS = 1,000,000 / 86,400 ≈ 12
Peak redirect RPS ≈ 116 × 5 ≈ 580
```

Use peak figures when assessing load balancing, database reads, cache throughput, and network capacity.

### 4.2 Storage estimation

Suppose each new URL mapping occupies roughly 500 bytes before database overhead.

```text
1,000,000 new mappings/day × 500 bytes = 500 MB/day
500 MB/day × 365 ≈ 182.5 GB/year
```

Add space for indexes, replication, backups, metadata, analytics, and growth. Retention rules can materially change the estimate.

### 4.3 Bandwidth estimation

If a response averages 1 KB and the service handles 1,000 requests/second, the response payload is about 1 MB/second. Also account for request traffic, protocol overhead, retries, and cross-region transfers.

### 4.4 Common bottlenecks

#### Database

**Signals:** Slow queries, lock contention, high CPU, connection exhaustion.

**Options:** Query tuning, indexing, connection pooling, read replicas, caching, partitioning, or sharding when needed.

#### Application

**Signals:** CPU saturation, memory pressure, thread pool exhaustion, long request queues.

**Options:** Profiling, efficient asynchronous I/O, background jobs, horizontal scaling.

#### Network

**Signals:** High latency, packet loss, constrained throughput.

**Options:** CDN, payload reduction, connection reuse, regional placement, and appropriate protocols.

### 4.5 Capacity planning

Estimate:

- **Compute:** CPU, memory, and instance count.
- **Storage:** Primary data, logs, indexes, backups, and growth.
- **Network:** Bandwidth, data transfer, and regional latency.
- **Resilience capacity:** Headroom during failover and traffic spikes.
- **Operational capacity:** Monitoring, on-call, patching, and recovery.

### 4.6 Step 2 deliverables

- Average and peak traffic estimates.
- Read/write ratio and growth assumptions.
- Storage and bandwidth projections.
- Initial compute and scaling estimates.
- Expected bottlenecks and mitigation options.

> **Key takeaway:** Let workload estimates inform infrastructure decisions rather than guessing the required scale.

---

## 5. Step 3: High-Level Design, Services, APIs, and Communication

High-Level Design (HLD) describes the main components and how they work together. It should be understandable without implementation-level code.

### 5.1 Identify core components

A URL shortening system might have:

1. Client application.
2. Load balancer or ingress.
3. API and URL creation logic.
4. Redirect handling logic.
5. Cache.
6. Primary database.
7. Message broker.
8. Analytics worker and reporting store.

These are logical responsibilities, not necessarily separate deployable microservices. A modular monolith can be an appropriate first implementation.

### 5.2 High-level request flows

**Create a short URL:**

```text
Client → Load Balancer → API → Short-code Generation → Database
```

**Resolve a short URL:**

```text
Client → Load Balancer → Redirect Handler → Cache
                                              └─ Cache miss → Database
```

**Record analytics:**

```text
Redirect Handler → Message Queue → Analytics Worker → Analytics Store
```

Keeping analytics asynchronous can reduce redirect latency, but analytics counts may be temporarily behind real traffic.

### 5.3 API design

Define clear contracts, validation, response codes, authorization, and failure behavior.

#### Create URL

`POST /api/urls`

```json
{
  "originalUrl": "https://example.com/products/123"
}
```

Illustrative response:

```json
{
  "shortUrl": "https://short.example/abc123"
}
```

#### Redirect

`GET /abc123` returns an appropriate HTTP redirect to the stored destination.

#### Analytics

`GET /api/urls/abc123/analytics`

```json
{
  "shortCode": "abc123",
  "totalClicks": 1500
}
```

**API checklist:** Authentication, resource-level authorization, input validation, errors, rate limiting, pagination where relevant, versioning, and idempotency where retries could cause duplicate work.

### 5.4 Synchronous communication

Synchronous calls are useful when a caller needs an immediate result. Common approaches include REST and gRPC.

- **Benefits:** Direct request/response semantics and straightforward workflows.
- **Costs:** Runtime coupling, additional network latency, and possible cascading failures.

**Example:** An order service requests payment authorization before confirming an order.

### 5.5 Asynchronous communication

Messaging allows producers and consumers to work independently. Examples include RabbitMQ, Kafka, Azure Service Bus, and Amazon SQS.

- **Benefits:** Decoupling, buffering, independent processing, resilience to temporary consumer downtime.
- **Costs:** Eventual consistency, duplicate handling, ordering, retries, dead-letter processing, and more complex debugging.

**Example:** An `OrderCreated` event triggers notifications, inventory updates, and analytics. Business-critical consistency rules still need explicit design.

### 5.6 Service boundaries and data ownership

Ask:

- Which component owns each business capability and data set?
- Where must transactions be atomic?
- How are errors and timeouts handled?
- Which calls can be asynchronous?
- How will requests be traced across components?

Unclear boundaries lead to duplicated business logic, tight coupling, and inconsistent data.

### 5.7 Step 3 deliverables

- High-level architecture and request flows.
- Component responsibilities and data ownership.
- API contracts and communication patterns.
- Trust boundaries and failure handling.
- Initial deployment and observability considerations.

> **Key takeaway:** A useful HLD explains not just which components exist, but how they interact and fail.

---

## 6. Step 4: Make Strategic Technology and Infrastructure Decisions

Choose technologies based on access patterns, scale, consistency, operations, security, cost, and the skills available to maintain them.

### 6.1 Relational vs. NoSQL databases

**Relational databases** such as PostgreSQL, SQL Server, and MySQL are well suited to structured relationships, transactional workloads, and complex querying.

**NoSQL databases** such as MongoDB, DynamoDB, and Cassandra can suit document, key-value, or particular high-scale access patterns. Their consistency, transaction, and query capabilities differ, so assess each product rather than assuming one common NoSQL behavior.

For payment records, transactional consistency may be essential. Some analytics workloads can tolerate delayed updates.

### 6.2 Caching strategy

Redis, Memcached, or application memory can reduce repeated reads.

**Cache-aside flow:**

1. Check the cache.
2. On a hit, return the cached mapping.
3. On a miss, read the database.
4. Populate the cache for subsequent requests.

Decide what to cache, time-to-live (TTL), invalidation rules, eviction policy, and fallback behavior. Consider stale values and cache stampedes.

A cache should improve performance without becoming an avoidable single point of failure.

### 6.3 Load balancing

A load balancer distributes requests across healthy application instances.

Benefits include improved availability, resource utilization, and horizontal scaling. Common routing approaches include round robin, least connections, weighted routing, and consistent hashing where appropriate.

### 6.4 Vertical vs. horizontal scaling

| Approach | Description | Trade-offs |
| --- | --- | --- |
| Vertical | Add CPU or memory to one server | Simple, but bounded by machine limits and cost |
| Horizontal | Add more service instances | Flexible, but requires state management and load balancing |

### 6.5 Replication

Database replicas can improve recovery options and, for supported topologies, read throughput. Design around replication lag, consistency requirements, failover, and operational complexity.

An asynchronously replicated read replica may temporarily return older data.

### 6.6 Availability and disaster recovery

- **RTO (Recovery Time Objective):** Maximum acceptable time to restore service.
- **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.

An illustrative design target of RTO = 30 minutes and RPO = 5 minutes means restoring service within 30 minutes while limiting potential data loss to approximately five minutes. Backups, replication, recovery automation, and drills must support these objectives.

### 6.7 Technology trade-off checklist

| Decision | Evaluate |
| --- | --- |
| SQL vs. NoSQL | Schema, transactions, consistency, access patterns |
| Redis vs. direct database reads | Latency, invalidation, memory cost, failure mode |
| REST vs. gRPC | Interoperability, contracts, performance, tooling |
| Sync vs. async | Latency, coupling, ordering, consistency |
| Monolith vs. microservices | Team size, deployment needs, scaling, operations |
| Containers vs. VMs | Isolation, portability, support model |
| Managed vs. self-hosted | Control, reliability, staffing, total cost |

### 6.8 Step 4 deliverables

- Technology and database selection with rationale.
- Cache and messaging choices.
- Deployment, scaling, and load-balancing approach.
- Recovery and availability plan.
- Cost estimates and documented trade-offs.

> **Key takeaway:** Technology should support the architecture and requirements, not dictate them.

---

## 7. Cross-Cutting Architectural Considerations

These concerns apply across all four steps and should not be postponed until implementation.

### 7.1 Security by design

- Authenticate users and workloads.
- Authorize access to individual resources and actions.
- Encrypt sensitive data in transit and at rest.
- Protect secrets and keys.
- Validate requests and rate-limit public APIs.
- Apply least privilege and network isolation.
- Threat-model important trust boundaries.

Internal service calls should not be assumed trustworthy solely because they originate within a private network.

### 7.2 Observability

- **Logs:** Record application and operational events.
- **Metrics:** Measure health, throughput, latency, and error rates.
- **Traces:** Follow a request through multiple components.

Distributed traces help identify which dependency contributes to a slow end-to-end request.

### 7.3 Resilience

Common controls include timeouts, bounded retries with backoff, circuit breakers, bulkheads, failover, and graceful degradation.

Avoid uncontrolled retries: they can amplify an outage by increasing load on already struggling services.

### 7.4 Data consistency

Decide where strong consistency is required and where eventual consistency is acceptable. Address transaction boundaries, idempotency, duplicate events, and message ordering.

Payment state may need strong consistency, while aggregate reporting may tolerate delays.

### 7.5 Cost and complexity

Every new service, queue, cache, database, or cluster adds monitoring, security, deployment, and support work. Evaluate whether the business benefit justifies that ongoing burden.

---

## 8. Worked Example: URL Shortening Platform

The example below connects requirements, capacity, architecture, and technology decisions.

### 8.1 Step-by-step decisions

| Step | Question | Example outcome |
| --- | --- | --- |
| Requirements | What must users do? | Create links, redirect, manage links, view analytics |
| Scale | How much traffic and data? | Estimate average/peak RPS, growth, storage, read-heavy access |
| HLD | Which components interact? | API, redirect handler, cache, database, analytics worker |
| Technology | What implementation fits? | Relational or key-value store, Redis if justified, load balancer, queue |

### 8.2 URL creation flow

1. Client submits a long URL.
2. API validates input and applicable permissions.
3. System generates a unique short code and handles collisions safely.
4. Mapping is persisted.
5. API returns the short URL.

### 8.3 Redirect flow

1. User requests the short URL.
2. Load balancer routes to a healthy instance.
3. Handler checks the cache.
4. On a miss, handler reads the database and may populate the cache.
5. Handler returns a redirect response.
6. A click event may be queued for asynchronous analytics.

### 8.4 Failure scenarios

| Failure | Expected behavior / design question |
| --- | --- |
| Cache unavailable | Fall back to database if it has enough spare capacity |
| Database unavailable | Cached redirects may continue; creation and misses may fail |
| Analytics worker unavailable | Queue events for later processing if capacity and retention permit |
| Application instance fails | Route to healthy instances via load balancer |
| Duplicate event delivery | Make analytics processing idempotent or deduplicate events |

The goal is not to pretend every failure is harmless. It is to understand the impact and choose proportionate controls.

---

## 9. How to Explain System Design in an Interview

A structured answer communicates architectural judgment better than immediately listing technologies.

### 9.1 Clarify requirements

“Before designing the architecture, I would clarify the core features, expected users, performance targets, and constraints.”

### 9.2 Estimate scale

“I would estimate traffic, storage, peak load, and growth to identify capacity requirements and likely bottlenecks.”

### 9.3 Present the high-level architecture

“Next, I would define the main components, their responsibilities, APIs, data ownership, and communication patterns.”

### 9.4 Justify technology choices

“I would choose the database, caching, messaging, and infrastructure based on consistency, scalability, reliability, operational complexity, and cost.”

### 9.5 Explain trade-offs and failure modes

“For a smaller team, I may begin with a modular monolith and extract services only when independent scaling or deployment provides clear value.”

Discuss what happens when a dependency fails, which data must be consistent, and how the system is monitored.

---

## 10. Final Checklist and Key Takeaways

### 10.1 Architecture review checklist

- [ ] Functional requirements and system scope are clear.
- [ ] Non-functional targets are measurable.
- [ ] Constraints and assumptions are documented.
- [ ] Average/peak traffic and data growth are estimated.
- [ ] Bottlenecks and capacity risks are identified.
- [ ] Major components and data ownership are defined.
- [ ] APIs and sync/async communication are justified.
- [ ] Database and cache choices match access patterns.
- [ ] Security controls and trust boundaries are included.
- [ ] Failure behavior, recovery, and availability are considered.
- [ ] Logs, metrics, and tracing are planned.
- [ ] Cost and operational complexity are reviewed.
- [ ] Alternatives and architectural decisions are recorded.

### 10.2 Summary

| Step | Focus | Outcome |
| --- | --- | --- |
| 1. Understand | Requirements, scope, constraints | Agreement on what to build |
| 2. Estimate | Traffic, storage, bottlenecks | Capacity and scaling assumptions |
| 3. Design | Components, APIs, interactions | Understandable high-level architecture |
| 4. Decide | Data stores, cache, infrastructure | Justified implementation strategy |

**Key principles:**

1. Requirements drive architecture.
2. Design for realistic workloads rather than hypothetical unlimited growth.
3. Keep the solution as simple as practical.
4. Make component interactions and ownership explicit.
5. Document trade-offs and revisit assumptions.
6. Plan for failures and recovery.
7. Include security and observability from the start.
8. Choose technology for business value, not novelty.

> **Final thought:** Good system design is not about using the most complex architecture. It is about understanding the problem and making informed decisions that produce a scalable, reliable, secure, maintainable, and cost-effective system.

---

## Source and scope

This guide expands the four-step blueprint in **System Design - Updated - Section 11.pdf** into practical architecture notes, illustrative calculations, examples, and interview guidance. Example figures and targets are assumptions for learning, not production benchmarks.
