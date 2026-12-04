# Midterm Practical Exam — Variant 7 (Golden AMI Web Fleet with Target-Tracking Scaling)

- **Student name:** Phe Rithika
- **Student ID:** e20220245
- **Learner Lab user name:** voclabs/user5623125=PHE_RITHIKA
- **Date completed:** 2026-12-04

## 1. Custom VPC & Routing
![scale-vpc subnets and public route table](images/01-scale-vpc-routing.png)

## 2. Golden AMI
![golden-web-v1 available, builder terminated](images/02-golden-ami-available.png)

## 3. Launch Template
![golden-lt details](images/03-golden-lt-details.png)

## 4. Security Group Chaining
![app-sg allows HTTP from lb-sg only](images/04-app-sg-chained.png)

## 5. Target-Tracking Policy
![cpu50-policy on golden-asg](images/05-cpu50-policy.png)

## 6. Load Test & Scale-Out
![CPU load and AlarmHigh in alarm](images/06-load-alarm-firing.png)
![Scale-out activity and two healthy targets](images/07-scale-out-healthy.png)

## 7. Page Through the Load Balancer
![Golden AMI page through golden-alb](images/08-alb-golden-page.png)

## 8. README Question
**Started but not enabled — what happens at scale-out, and why (1–3 sentences):**

If httpd was started but not enabled, the AMI would only capture the disk and not the running process, so every new server launched by golden-asg would boot with Apache stopped. These servers would fail the ALB health checks and show Unhealthy, so the scale-out would add no working capacity and the Auto Scaling group would keep replacing them.

## Clean-Up Confirmation
- [x] `golden-asg`, `golden-lt`, `golden-alb`, `golden-tg`, AMI `golden-web-v1` (deregistered) and its snapshot, `app-sg`, `lb-sg`, `scale-igw`, and `scale-vpc` deleted.
