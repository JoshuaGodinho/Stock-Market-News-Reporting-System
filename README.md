# VelocityFeed

**Real-Time Interest-Based News (Pub/Sub)**

A cloud-based news delivery system where readers subscribe to topics (markets, sports, politics, technology) and get updates the moment publishers post them. Built on a publish/subscribe model with multicast and classic distributed-systems algorithms, deployed on AWS.

## Business problem
Investors and readers are flooded with news, most of it irrelevant to them, and in markets a few minutes' delay can cost money. News platforms need to deliver the right story to the right people instantly, and keep doing it reliably as traffic spikes during big events.

## The problem
Build a system that:
- lets publishers post articles to specific topics,
- pushes each article in real time only to the subscribers of that topic,
- keeps delivering when a node fails,
- scales out as publishers, subscribers and message volume grow.

## The solution
Five components, deployed as microservices on **AWS EC2** inside a VPC:
1. **Publisher front end** (React): log in, compose and post articles to a topic.
2. **Publisher back end** (Java, Spring Boot, MongoDB): saves articles and forwards them to the broker.
3. **Broker** (Node.js, Express, MySQL): manages topic queues and **multicasts** each message to that topic's subscribers. Reliability comes from **leader election, replication, heartbeat protocols and mutual exclusion**.
4. **Subscriber front end** (React): sign up, choose interests and receive live notifications.
5. **Subscriber back end** (Spring Boot): authentication and message retrieval.

Throughput, latency and error rate were load tested with **Grafana k6**.

## Impact
- Readers get only the news they care about, the moment it's published.
- Topic-based multicast avoids broadcasting every message to everyone, which cuts bandwidth and server load.
- Leader election, replication and heartbeats keep the feed running through node failures.
- Services scale independently on AWS as audience size grows.

## Future improvements
- Cluster and replicate servers for more fault tolerance.
- Use a faster distributed store such as Redis for retrieval.
- Add distributed queues for job processing.

## Tech stack
React, JavaScript, Java, Spring Boot, MongoDB, Node.js, Express, MySQL, AWS EC2, VPC, Grafana k6

## Repository layout
| Folder | Component |
|---|---|
| `frontend/pub-sub-app` | Publisher and subscriber React app |
| `backend` | Spring Boot back end |
| `broker` | Node.js broker |

## How to run
```bash
# Broker
cd broker && npm install && node index3.js
# Back end (needs a MongoDB connection configured in application properties)
cd backend && ./mvnw spring-boot:run
# Front end
cd frontend/pub-sub-app && npm install && npm start
```
