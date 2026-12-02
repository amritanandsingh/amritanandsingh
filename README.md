# Amrit Anand Singh

**Backend engineer · Node.js, Java and AWS**

I’m a Member of Technical Staff II at Aquera in Bengaluru. I build services that keep employee accounts in sync across HR and identity systems. I work directly with customers from the first field-mapping session through testing, sign-off and live support. Previously, I worked on Spring Boot banking services at Wipro.

## Selected projects

### Network Identity Provider

Should an app approve a transaction shortly after a SIM change? This Express service checks Nokia network signals against rules each app stores in DynamoDB, including a cooldown after a SIM swap. [Read the transaction checks](https://github.com/amritanandsingh/Network-Identity-Provider/blob/main/validateTheTransaction.mjs) · [View the demo](https://github.com/amritanandsingh/Network-Identity-Provider/blob/main/N_IDPs.mp4)

### Purchase-intent prediction API

I built a Python API that estimates whether an online shopping session will end in a purchase. The command-line tool and HTTP service share one prediction path. Tests check that identical sessions stay in the same data split and that HTTP predictions match local results. [Explore the project](https://github.com/amritanandsingh/Machine-Learning-Zoom-Camp/tree/main/online-shoppers-midterm) · [Read the tests](https://github.com/amritanandsingh/Machine-Learning-Zoom-Camp/blob/main/online-shoppers-midterm/tests/test_project.py)

### Raspberry Pi pose tracker

The camera bindings and the pose model needed different Python versions on my Pi. I kept camera capture in the host process and ran MediaPipe in a persistent worker. Frames stay in memory and the program writes pose measurements to CSV. [Read the capture and worker code](https://github.com/amritanandsingh/observer-503/blob/main/main.py)

## Production engineering

- **Identity provisioning.** Built a SCIM 2.0 connector for bulk account provisioning. Batching and pagination handle large directories, and idempotent updates let interrupted jobs retry safely.
- **Workflow reliability.** Built an OpenAPI-driven engine that schedules connector jobs, supervises child processes and cleans up stranded workers. Streamed connector logs to OpenSearch so engineers could trace failed runs.
- **API performance.** Tuned Lambda concurrency and API Gateway throttling for burst traffic. The APIs handled **up to 47,000 requests per second in load tests**.

**Certifications** · AWS Certified Solutions Architect – Associate · AWS Certified Cloud Practitioner

[Connect with me on LinkedIn](https://www.linkedin.com/in/amrit-singh-687436345/)
