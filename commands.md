# Commands Used

## Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Verify CloudWatch Metrics

CloudWatch Console

EC2 → CPUUtilization

---

## Install stress-ng

```bash
sudo apt install stress-ng -y
```

---

## Generate High CPU Usage

```bash
stress-ng --cpu 2 --timeout 300s
```

---

## Check CPU Usage

```bash
top
```

or

```bash
htop
```

---

## Verify Alarm

CloudWatch Console

CloudWatch → Alarms

Expected States:

- OK
- In Alarm
- OK (After Recovery)

---

## SNS

- Create SNS Topic
- Subscribe Email
- Confirm Subscription
- Receive Alarm Email

---

## Alarm Configuration

Metric:
CPUUtilization

Threshold:
Greater than 70%

Statistic:
Average

Evaluation Period:
5 Minutes
