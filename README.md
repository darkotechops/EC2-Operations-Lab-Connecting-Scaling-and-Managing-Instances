# Computing Solutions

This lab demonstrates how to vertically scale an Amazon EC2 instance, improving application performance by increasing the instance size.

## Lab Overview
This lab covers the following topics:
- **Connecting to an EC2 instance** using Amazon EC2 Session Manager
- **Starting and stopping an EC2 instance** via the Amazon EC2 console
- **Changing the EC2 instance type** to a larger instance for vertical scaling

---

## Scaling in Amazon EC2

In Amazon EC2 (Elastic Compute Cloud), **vertical scaling** and **horizontal scaling** are two methods for adjusting the capacity of your infrastructure to meet demand. Here’s a breakdown of both:

### Vertical Scaling (Scaling Up/Down)

Vertical scaling involves adjusting the resources of a single instance by increasing or decreasing its capacity. This is typically done by changing the instance type to one with more CPU, memory, or storage.

- **Scaling Up**: Upgrade to a more powerful EC2 instance with greater resources (e.g., more CPU, RAM, and storage).
- **Scaling Down**: Downgrade to a smaller instance to reduce resource allocation.

#### Example
- **Scale-up**: Moving from a `t2.micro` instance to a `m5.2xlarge` instance is a vertical scale-up.

#### Pros:
- Simple to implement as it involves only one instance.
- Ideal for applications that require a single, large machine, such as databases.

#### Cons:
- Limited by the maximum instance size you can scale to.
- If the instance becomes overloaded, there is no other server to share the load.

---

### Horizontal Scaling (Scaling Out/In)

Horizontal scaling involves adding or removing multiple instances to distribute the load across several machines. This is commonly used to handle increased traffic by adding more servers.

- **Scaling Out**: Add more EC2 instances to distribute the load across multiple machines.
- **Scaling In**: Reduce the number of instances when the demand decreases.

#### Example
- **Scale-out**: Starting with one EC2 instance, then scaling out to five instances to handle increased traffic.

#### Pros:
- Offers more flexibility as you can scale out indefinitely.
- Reduces the risk of a single point of failure by distributing the load.
- Best suited for distributed applications, such as microservices.

#### Cons:
- More complex to manage because it requires handling load balancing, instance provisioning, and instance synchronization.

---

### Which to Choose?

- **Vertical Scaling** is ideal for workloads that are difficult to distribute across multiple instances, such as traditional databases or monolithic applications.
- **Horizontal Scaling** is better for applications that are designed to be distributed, like web servers or microservices, where you can handle increased load by adding more instances.

---
