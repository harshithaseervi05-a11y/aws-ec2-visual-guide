# Creating an EC2 Instance in the AWS Management Console

A hands-on guide to launching, connecting to, and terminating an Amazon EC2 instance, based on my own practice in the AWS Management Console.

## What I did

- Launched an EC2 instance named **harshitha_linux**
- Region: **Asia Pacific (Mumbai)**
- AMI: **Amazon Linux 2023**
- Instance type: **t3.micro** (2 vCPU, 1 GiB memory, free-tier eligible)
- Login choice: proceeded without a key pair, with default AWS service access enabled
- Connected to the instance using **EC2 Instance Connect** (browser-based SSH)
- Practised Linux commands as `ec2-user`: `ls`, `pwd`, `ls -l`, `ls -a`, `touch`, `echo` and `cat`
- Created my first file, `hello.txt`, containing "Welcome to AWS EC2"
- Terminated the instance after practice to avoid unnecessary charges

## Steps

1. Sign in to the AWS Management Console and select the Asia Pacific (Mumbai) region.
2. Open **EC2** and review the dashboard.
3. Choose **Launch instance** and name the instance `harshitha_linux`.
4. Choose the **Amazon Linux 2023** machine image.
5. Choose the **t3.micro** instance type.
6. Review the key pair choice. For production, a key pair is recommended; for this browser-based practice, I proceeded without one.
7. Review the network and security settings before launching.
8. Review the configuration and launch the instance.
9. Verify that the instance reaches the **Running** state with 3/3 status checks passed.
10. Connect using **EC2 Instance Connect** and practise Linux commands.
11. Terminate the instance when practice is complete.

## Key learnings

- An **AMI** is the template, containing the operating system and software, used to launch an instance.
- The **instance type** defines CPU and memory. The t3.micro provides 2 vCPU and 1 GiB of memory.
- A **security group** acts as a virtual firewall controlling inbound and outbound traffic.
- **EC2 Instance Connect** allows browser-based SSH access without managing key files.
- Practice instances should always be terminated to avoid billing surprises.

## Safer production practices

- Use a **key pair** instead of proceeding without one.
- Restrict SSH (port 22) to your own IP address instead of opening it to the world.
- Use IAM roles instead of long-term access keys on instances.
- Hide instance identifiers and IP addresses in screenshots shared publicly.

## Interview questions

1. **What is Amazon EC2?** A web service that provides resizable virtual servers in the cloud.
2. **What is an AMI?** An Amazon Machine Image: a template containing the operating system and software needed to launch an instance.
3. **What is a security group?** A stateful virtual firewall that controls traffic to and from an instance.
4. **What is the difference between stop and terminate?** Stop shuts down the instance while its EBS data remains; terminate permanently deletes the instance.
5. **What is a key pair used for?** Secure SSH authentication to the instance using public-key cryptography.

The complete guide contains 14 interview questions with answers.

## Full guide

The complete 15-page illustrated PDF guide is included in this repository: `Harshitha-B-AWS-EC2-Visual-Guide.pdf`

It covers 18 numbered stages, my exact configuration, a Linux command reference, security and cost-management principles, production use cases, 14 interview questions with answers, and a one-page revision checklist.

## Acknowledgement

I sincerely thank Ulhas Narwade (Cloud Messenger) for his guidance and encouragement, and Amazon Web Services (AWS) for a platform where students can practise genuine cloud skills.

## Connect with me

- LinkedIn: https://www.linkedin.com/in/harshitha-seervi9
- GitHub: https://github.com/harshithaseervi05-a11y

---

*Part of my cloud learning journey as a final-year Electronics and Communication Engineering student interested in VLSI, embedded systems and information technology.*
