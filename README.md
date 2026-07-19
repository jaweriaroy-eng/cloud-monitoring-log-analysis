# AWS Cloud Monitoring & Log Analysis

## Project Overview

This project demonstrates how to monitor an Amazon EC2 instance using Amazon CloudWatch. It includes creating CPU utilization alarms, configuring Amazon SNS email notifications, testing alarm triggering with a stress workload, and verifying automatic alarm recovery.

The objective of this project is to understand how AWS monitoring and alerting work in a real-world production environment.

---

## Services Used

- Amazon EC2
- Amazon CloudWatch
- Amazon SNS
- Ubuntu Linux
- stress-ng

---

## Project Architecture

```
+----------------------+
|      Amazon EC2      |
|    Ubuntu Instance   |
+----------+-----------+
           |
           | CPU Metrics
           v
+----------------------+
|   Amazon CloudWatch  |
|  CPU Utilization     |
|      Monitoring      |
+----------+-----------+
           |
           | Threshold > 70%
           v
+----------------------+
| CloudWatch Alarm     |
+----------+-----------+
           |
           | Trigger
           v
+----------------------+
| Amazon SNS           |
| Email Notification   |
+----------+-----------+
           |
           v
      Email Inbox
```

---

# Objectives

- Monitor EC2 CPU utilization
- Create CloudWatch Alarm
- Configure SNS Email Notification
- Generate high CPU load using stress-ng
- Trigger the alarm
- Verify alarm recovery after stopping the workload

---

# Alarm Configuration

| Setting | Value |
|----------|-------|
| Metric | CPUUtilization |
| Threshold | Greater than 70% |
| Evaluation Period | 5 Minutes |
| Statistic | Average |
| Notification | Amazon SNS Email |

---

# Testing Procedure

### Step 1

Created an EC2 instance running Ubuntu.

### Step 2

Opened Amazon CloudWatch.

### Step 3

Selected the EC2 CPUUtilization metric.

### Step 4

Created a CloudWatch Alarm with a threshold of 70%.

### Step 5

Created an Amazon SNS topic and subscribed an email address.

### Step 6

Confirmed the email subscription.

### Step 7

Installed stress-ng.

### Step 8

Generated CPU load using:

```bash
stress-ng --cpu 2 --timeout 300s
```

### Step 9

Observed CloudWatch Alarm changing from:

OK

↓

In Alarm

### Step 10

Stopped the workload after the test.

### Step 11

Verified that the alarm automatically returned to the OK state.

---

# Results

Successfully monitored EC2 CPU usage.

Successfully generated CPU load.

Successfully triggered the CloudWatch Alarm.

Successfully received SNS Email Notification.

Successfully verified automatic alarm recovery.

---

# Skills Demonstrated

- AWS CloudWatch
- Amazon SNS
- EC2 Monitoring
- Cloud Monitoring
- Alert Configuration
- Linux Administration
- System Monitoring
- AWS Operations

---

# Author

Hafiza Jaweria Naz
