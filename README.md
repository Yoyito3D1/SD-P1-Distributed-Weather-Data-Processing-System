# 🌦️ Distributed Weather Data Processing System 🌦️

Welcome to this project! 🚀  
This system demonstrates a distributed client-server architecture for processing weather data efficiently. The project explores both **direct communication** (gRPC) and **indirect communication** (Publisher/Subscriber with RabbitMQ) to analyze the benefits, scalability, and fault tolerance of each approach.

---

## 🎯 Project Overview
The goal of this project is to simulate a distributed system where:

1. **Sensors (clients)** collect raw weather data.
2. **Servers** process the incoming data and store results in Redis.
3. **Proxies/terminals** retrieve and display processed data at regular intervals using tumbling windows.

The system is implemented using two communication paradigms:

- **Direct Communication:** gRPC client-server model for high efficiency and low-latency processing.
- **Indirect Communication:** Publisher/Subscriber model with RabbitMQ for asynchronous, decoupled, and scalable message handling.

---

## 🛠️ Features & Implementation

### Direct Communication (gRPC)
- Sensors send data every 2 seconds to a load balancer.
- Load balancer distributes tasks to three hardcoded processing servers via gRPC.
- Processed data is stored in Redis, and proxies retrieve aggregated results every 10 seconds.
- Efficient, stateful, and suitable for applications requiring high-speed, reliable responses.

### Indirect Communication (Publisher/Subscriber)
- Sensors publish messages asynchronously to RabbitMQ queues.
- Servers consume messages from the queues and store results in Redis.
- Proxies fetch and display results similarly, ensuring decoupling and fault tolerance.
- Highly scalable and robust, supporting multiple subscribers without affecting message delivery.

---

## 📊 System Design Decisions
- **Processes & concurrency:** Sensors and servers run as separate processes to mimic real distributed nodes.
- **Redis usage:** Acts as fast in-memory storage for processed data, allowing quick aggregation and retrieval.
- **Fault tolerance:** Using RabbitMQ removes single points of failure in indirect communication. For direct communication, redundancy in load balancers and proxies can mitigate failures.
- **Communication patterns:** 
  - Direct gRPC: asynchronous, push, transient, stateless, one-to-one.
  - Publisher/Subscriber: asynchronous, push, persistent, stateful, one-to-many.

---

## 💡 Benefits & Insights
- Demonstrates practical differences between direct and indirect distributed communication.
- Highlights trade-offs in scalability, fault tolerance, and message reliability.
- Reinforces concepts of stateful vs. stateless communication, persistent vs. transient messaging, and message decoupling with MOM.
- Provides hands-on experience with gRPC, RabbitMQ, and Redis in a real-world inspired distributed system scenario.

---

## 🙌 Contributions & Credits
- Developed as part of a university distributed systems course.
- Implements modern middleware and communication patterns.
- Inspired by theoretical exercises in distributed architectures, fault tolerance, and scalability best practices.

---

## 📫 Contact & Support
Feel free to open an issue or reach out for questions, improvements, or collaboration! ✉️  

Thank you for checking out this project! 🚀  
Learn, build, and explore distributed systems with practical examples! 🌦️💡
