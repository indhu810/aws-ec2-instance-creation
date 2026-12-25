# Creating an Amazon EC2 Instance ☁️

Hands-on practice of launching, configuring, connecting to, and terminating Amazon EC2 instances using the **AWS Management Console** — documented with visual infographic PDF guides.

**By [INDHU K](https://www.linkedin.com/in/indhu-k-278530346)**
Aspiring Java Developer | Core Java | SQL | JDBC | Spring Boot | Building Real-World Projects

- 💼 LinkedIn: [linkedin.com/in/indhu-k-278530346](https://www.linkedin.com/in/indhu-k-278530346)
- 🐙 GitHub: [github.com/indhu810](https://github.com/indhu810)
- 📍 Greater Chennai Area

> I am learning cloud step by step along with my Java journey. This repository shows hands-on practice, not production experience.

---

## 📄 Documents in this repository

| Guide | What it covers |
|---|---|
| [Amazon-Linux-EC2-Instance-Creation-Indhu-K.pdf](Amazon-Linux-EC2-Instance-Creation-Indhu-K.pdf) | Creating EC2 instances with **Amazon Linux 2023** — 18-page visual infographic with screenshots, procedure, interview Q&A, and production use cases |
| [Ubuntu-EC2-Instance-Creation-Indhu-K.pdf](Ubuntu-EC2-Instance-Creation-Indhu-K.pdf) | Creating an EC2 instance with **Ubuntu Server 26.04 LTS** — 13-page visual infographic with screenshots, procedure, Ubuntu vs Amazon Linux, interview Q&A, and production use cases |

Instance IDs, IP addresses, and network IDs in the screenshots are masked for safe sharing.

---

## 🧪 What I practised

### Amazon Linux 2023
- Launched instances named `indhu-ec2` and `aws-server2` (t3.micro, 8 GiB gp3 storage)
- Verified the instance was **Running** with **3/3 status checks passed**
- Connected using **EC2 Instance Connect** (browser terminal, user `ec2-user`)
- Practised Linux commands: `mkdir`, `ls`, `cd`, `cd ..`, `history`, `clear`
- Tested **Stop / Start** and observed that the public IP can change after a stop/start
- **Terminated** both instances after practice to avoid unnecessary cost

### Ubuntu Server 26.04 LTS
- Launched an instance named `ec2_in-ubuntu` (Canonical Ubuntu AMI, t3.micro)
- Connected through the browser terminal as the default `ubuntu` user
- Practised Linux commands: `clear`, `mkdir 2pro`, `ls`, `history`
- **Terminated** the instance after practice to avoid unnecessary cost

---

## 🛠️ Implementation steps (summary)

1. Sign in to the AWS Management Console and select the Region.
2. Go to **EC2 → Instances → Launch instances**.
3. Enter a **Name** and tags for the instance.
4. Choose an **AMI** — Amazon Linux 2023 or Ubuntu Server LTS (verify the publisher, e.g. Canonical for Ubuntu).
5. Choose an **instance type** (I used `t3.micro` for practice).
6. Configure the **key pair** — for production, create/use a key pair or AWS Systems Manager; proceeding without a key pair is not recommended.
7. Configure **network settings** and a **security group** with least-privilege rules (SSH only from My IP).
8. Configure **storage** (EBS root volume).
9. Review the summary and click **Launch instance**.
10. Wait until the instance state is **Running** and status checks pass.
11. Click **Connect** and open the browser terminal (EC2 Instance Connect).
12. Practise Linux commands and verify the system.
13. When finished, **Stop** the instance to pause it, or **Terminate** it to delete it and avoid running cost. Termination cannot be undone, and the root EBS volume is deleted by default in this setup.

---

## 🐧 Amazon Linux vs Ubuntu (quick comparison)

| Feature | Amazon Linux 2023 | Ubuntu Server LTS |
|---|---|---|
| Publisher | Amazon | Canonical |
| Default user | `ec2-user` | `ubuntu` |
| Package manager | `dnf` | `apt` |
| Support model | Amazon-maintained, optimised for AWS | Long-Term Support (LTS) releases |
| Typical use | AWS-native workloads | General-purpose servers, large community ecosystem |

---

## 💻 Commands I used

```bash
mkdir aws        # create a directory
ls               # list files and directories
cd aws           # move into a directory
cd ..            # move back to the parent directory
history          # show previously run commands
clear            # clear the terminal screen
```

Useful first-login checks:

```bash
whoami           # current user
hostname         # instance hostname
cat /etc/os-release   # operating system details
df -h            # disk usage
free -h          # memory usage
```

---

## 🎯 Interview topics covered in the PDFs

- What is Amazon EC2? What is an AMI?
- Instance types and burstable instances (t3.micro)
- Key pairs and why proceeding without one is risky
- Security groups vs NACLs
- Public IP vs private IP vs Elastic IP
- EBS volumes vs instance store
- Stop vs Start vs Reboot vs Terminate
- EC2 status checks
- Region vs Availability Zone
- Connecting with SSH, EC2 Instance Connect, and SSM Session Manager
- IAM roles for EC2 (instead of hard-coded access keys)
- Reducing EC2 cost and cleaning up resources
- Hosting a Java / Spring Boot application on EC2

---

## 🏭 Real-time production use cases

- Hosting Java / Spring Boot REST APIs behind an Application Load Balancer with Auto Scaling
- Web servers and reverse proxies (Nginx / Apache)
- CI/CD build agents
- Docker container hosts
- Development and testing environments
- Batch processing and background workers
- Migrating legacy applications to the cloud

A typical production setup places EC2 instances in private subnets across multiple Availability Zones, behind a load balancer, with an IAM role, least-privilege security groups, CloudWatch monitoring, and data in services such as RDS and S3.

---

## ✅ Best practices I learned

- Always check the **Region** before launching resources.
- Use **least-privilege security group** rules — never open SSH to the whole internet.
- Use a **key pair or SSM** for access in real environments; keep private keys safe.
- **Tag** resources so they are easy to identify and manage.
- Set **billing alerts** and monitor cost.
- **Terminate** practice instances when finished; stopped instances can still incur EBS charges.
- Take **snapshots/backups** before termination if the data matters.
- Enable **termination protection** for important production instances.

---

## 🌱 What I learned

Creating an EC2 instance is not only about clicking **Launch**. I learned how the AMI, instance type, key pair, security group, storage, and networking work together, how to connect and practise Linux commands, and why cleaning up resources is an important cloud habit.

Learning in public, one hands-on lab at a time. 🚀

---

**INDHU K** — Aspiring Java Developer | Learning Cloud Hands-On
[LinkedIn](https://www.linkedin.com/in/indhu-k-278530346) · [GitHub](https://github.com/indhu810)
- Portfolio: https://indhu810.github.io/
