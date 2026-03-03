
# AWS CloudWatch Monitoring with Alarms and Dashboard

This project demonstrates how to monitor AWS infrastructure using Amazon CloudWatch. 
The lab deploys an EC2 instance, monitors CPU utilization, creates automated alarms, 
sends notifications through Amazon SNS, and visualizes metrics using a CloudWatch dashboard.

---

## Project Overview

Monitoring infrastructure is critical in cloud environments to ensure reliability and performance.

In this project I deployed an EC2 instance and configured AWS CloudWatch to monitor CPU utilization.
When CPU usage exceeds a defined threshold, an alarm is triggered and a notification is sent through Amazon SNS.

This project also demonstrates how to visualize infrastructure metrics using a CloudWatch dashboard.

---

## Technologies Used

- AWS EC2
- Amazon CloudWatch
- Amazon SNS
- Amazon Linux
- SSH
- stress-ng (CPU stress testing tool)

---

## Architecture

Internet  
   |  
EC2 Instance  
   |  
CloudWatch Metrics  
   |  
CloudWatch Alarm  
   |  
SNS Notification  
   |  
Email Alert  

---

## Deployment Steps

1. Launched an EC2 instance in AWS
2. Connected to the instance using SSH
3. Installed stress-ng to simulate CPU load
4. Created an SNS topic for notifications
5. Subscribed an email endpoint to the SNS topic
6. Monitored CPU utilization using CloudWatch metrics
7. Created a CloudWatch alarm to trigger when CPU usage exceeded the threshold
8. Generated CPU load to trigger the alarm
9. Received SNS email notification
10. Created a CloudWatch dashboard to visualize metrics

---

## Security Notes

For lab purposes, SSH access was allowed from anywhere (0.0.0.0/0).

In production environments access should be restricted to:

- Specific IP addresses
- VPN access
- Bastion hosts

---

## Screenshots

### CloudWatch CPU Metrics
![CPU Metrics](cloudwatch-cpu-baseline.png)

### SNS Topic Created
![SNS Topic](sns-topic-myservermonitor.png)

### SNS Email Subscription
![SNS Subscription](sns-subscription-confirmed.png)

### Installing stress-ng
![Stress Tool](ssh-stressng-installed.png)
