# ScaleFlow

Modern e-commerce platforms experience unpredictable fluctuations in incoming API requests due to flash sales, seasonal demand, promotional events and changes in user activity. Traditional systems with static resource allocation often suffer from server overload, increased response latency, request failures and inefficient resource utilization during low-traffic periods.

The objective of this project is to design and implement a containerized distributed system that dynamically monitors incoming API traffic, automatically scales worker containers based on real-time demand, and intelligently distributes requests across available instances.

The system will simulate realistic e-commerce traffic across three independent API services, each having its own master controller and dynamically scalable worker containers. It will continuously monitor request rates, CPU utilization, memory consumption, response latency and worker health to make autonomous scaling and load-balancing decisions.

The system aims to achieve high availability, fault tolerance, reduced response latency and efficient resource utilization without manual intervention.
