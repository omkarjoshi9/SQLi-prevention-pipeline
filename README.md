# SQL Injection Detection & Prevention Pipeline

**Cloud-native, real-time SQLi detection on AWS. What the edge misses, the pipeline still catches.**

[![Watch the demo](media/demo-preview.gif)](video/out/sqli-pipeline.mp4)

<sub>▶ Click the preview to open the full 52-second demo video ([`video/out/sqli-pipeline.mp4`](video/out/sqli-pipeline.mp4)). The video is a motion-graphics project in [`video/`](video/).</sub>

<p align="center">
  <img src="Architecture-diagram.png" width="560" alt="Architecture diagram">
</p>

---

## Contents

1. [Overview](#1-overview)
2. [Why this exists](#2-why-this-exists)
3. [How it works](#3-how-it-works)
4. [Components](#4-components)
5. [Detection model](#5-detection-model)
6. [Worked example](#6-worked-example)
7. [Lambda code](#7-lambda-code)
8. [Testing](#8-testing)
9. [Demo video](#9-demo-video)
10. [References](#10-references)

---

## 1. Overview

This project implements a real-time SQL Injection (SQLi) detection and alerting pipeline using AWS managed services. It mirrors enterprise-grade monitoring practice for applications backed by relational databases.

It analyzes the SQL queries executed on Amazon RDS, flags anomalous or malicious patterns, and raises alerts through Amazon SNS. Request filtering at the edge is handled by Amazon CloudFront with AWS WAF.

## 2. Why this exists

SQL injection remains one of the most persistent and high-impact web vulnerabilities. A WAF alone gives no visibility into the SQL that actually reaches the database.

This pipeline closes that gap by:

- giving **post-execution visibility** into SQL queries
- **combining WAF filtering with backend SQL analysis**
- detecting and alerting **in real time**
- demonstrating a **production-style cloud security pipeline**

[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) is the intentionally vulnerable application used to generate SQLi patterns safely.

## 3. How it works

```mermaid
flowchart LR
    U([User]) --> CF[CloudFront]
    CF --> WAF[AWS WAF]
    WAF --> ALB[ALB]
    ALB --> ECS[ECS<br/>Juice Shop]
    ECS --> RDS[(RDS MySQL)]
    RDS -- general log --> CW[CloudWatch Logs]
    CW -- subscription filter --> L[Lambda<br/>sqli-detector]
    L --> SNS[SNS alert]
    L -. optional IP block .-> WAF
```

1. Traffic enters through **CloudFront**, filtered by **WAF** with AWS-managed SQLi and bad-input rule sets.
2. Clean traffic reaches **ECS** through the **ALB**; the app queries **RDS**.
3. RDS writes every query to its general log, exported to **CloudWatch**.
4. A subscription filter streams the log to **Lambda**, which scores each query.
5. Anything over the threshold is published to **SNS**, with the detection rationale and score. Lambda can also add the source IP to a WAF IP set.

---

## 4. Components

### 4.1 Amazon CloudFront
- Global CDN entry point
- Reduces latency and isolates the backend
- Origin for the WAF WebACL
- Keeps attackers from reaching the ALB/ECS directly

<img src="Screenshots/cloudfront.png" width="700" alt="CloudFront distribution">

### 4.2 AWS WAF
- Attached to the CloudFront distribution (global scope)
- Applies AWS-managed SQLi and bad-input rule sets
- Filters malicious payloads before they reach the application

<img src="Screenshots/waf.png" width="700" alt="WAF WebACL">
<img src="Screenshots/waf2.png" width="700" alt="WAF rules">

### 4.3 Application Load Balancer
- Routes sanitized traffic to ECS tasks
- Performs health checks
- Forms the core of the application access layer

<img src="Screenshots/alb.png" width="700" alt="Application Load Balancer">

### 4.4 Amazon ECS (Juice Shop)
- Runs the OWASP Juice Shop container
- Talks to RDS for SQL operations
- Enables realistic SQL injection testing

<img src="Screenshots/ecs.png" width="700" alt="ECS service">

### 4.5 Amazon RDS (MySQL)
- Primary data store for the application
- Produces SQL query logs (general log)
- Exports logs to CloudWatch

<img src="Screenshots/rds.png" width="700" alt="RDS instance">

### 4.6 Amazon CloudWatch Logs
- Stores the RDS SQL logs
- Forwards them to Lambda through a subscription filter

<img src="Screenshots/cloudwatch.png" width="700" alt="CloudWatch log group">

### 4.7 AWS Lambda: the SQLi detection engine
- Parses SQL logs
- Rule-based SQLi detection
- Anomaly scoring
- Severity evaluation
- Publishes alerts through SNS
- Updates WAF IP sets (optional)

<img src="Screenshots/lambda.png" width="700" alt="Lambda function">

### 4.8 Amazon SNS
- Delivers real-time alerts containing the SQL query
- Includes the detection rationale and severity score

<img src="Screenshots/sns.png" width="700" alt="SNS topic">

---

## 5. Detection model

### 5.1 Rule-based score

| Signal | Points |
| --- | --- |
| `UNION` keyword | +2 |
| Tautology `1=1` | +2 |
| SQL comment (`--`, `/*`, `*/`) | +1 |
| `INFORMATION_SCHEMA` access | +3 |
| Query longer than 150 characters | +1 |

### 5.2 Anomaly (ML-like) score

Each indicator adds a weight: `UNION` 1.4, `DROP` 2.0, `INFORMATION_SCHEMA` 2.5, `1=1` 1.6, comment tokens 0.8, `SELECT * FROM` 0.4, plus a length penalty beyond 200 characters.

### 5.3 Final evaluation

```
final_score = rule_score × 0.7 + ml_score × 0.3
```

The query is treated as an attack when **`final_score ≥ 3`** (configurable through `BLOCK_THRESHOLD`). An alert is also published whenever the rule score alone reaches 2.

## 6. Worked example

Query: `' UNION SELECT * FROM information_schema.tables --`

| | UNION | comment | INFORMATION_SCHEMA | SELECT * | **Total** |
| --- | --- | --- | --- | --- | --- |
| Rule | 2 | 1 | 3 | n/a | **6.0** |
| ML | 1.4 | 0.8 | 2.5 | 0.4 | **5.1** |

`final = 6.0 × 0.7 + 5.1 × 0.3 = 5.73` → above the threshold of 3, so an alert fires.

## 7. Lambda code

The full detector is in [`Lambda/sql-detector.py`](Lambda/sql-detector.py). It is configured through environment variables: `SNS_TOPIC`, `WAF_SCOPE`, `WAF_IP_SET_ID`, `WAF_IP_SET_NAME`, `BLOCK_THRESHOLD`.

## 8. Testing

Send these payloads to the app (for example `?q=<payload>`):

```
' OR 1=1 --
UNION SELECT email, password FROM users --
' UNION SELECT * FROM information_schema.tables --
```

Expected behavior:

- CloudFront / WAF may block the request.
- If it passes, RDS logs the query.
- CloudWatch triggers Lambda.
- SNS sends an alert.

> Only test against infrastructure you own. Juice Shop is deliberately vulnerable.

## 9. Demo video

[![Demo](media/demo-preview.gif)](video/out/sqli-pipeline.mp4)

A 52-second motion-graphics walkthrough that follows one malicious query through the whole pipeline. It was generated with the `motion-video-skill`; the source (HTML scenes, direction notes, manifest) is in [`video/`](video/) and the final renders are in [`video/out/`](video/out/).

## 10. References

- OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
- The CloudFront-hosted instance (https://d3c8rnxucib2vp.cloudfront.net) sits behind WAF and this detection pipeline.
