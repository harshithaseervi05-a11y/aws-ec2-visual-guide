# Creating an EC2 Instance in the AWS Management Console: Visual Guide

By **Harshitha B**, final-year B.E. Electronics and Communication Engineering
student at Meenakshi College of Engineering, India, with interests in VLSI,
embedded systems and information technology.

This repository contains my screenshot-by-screenshot visual guide to launching
my first Amazon EC2 instance and practising essential Linux commands on it.
I documented the process in 18 numbered stages, including the reason behind
every configuration choice and the security and cost considerations involved.

## Configuration used

| Setting | Configuration |
| --- | --- |
| Region | Asia Pacific (Mumbai) |
| Instance name | harshitha_linux |
| Machine image (AMI) | Amazon Linux 2023 (kernel-6.18), 64-bit (x86), user `ec2-user` |
| Instance type | t3.micro (2 vCPU, 1 GiB memory, free-tier eligible) |
| Key pair | Proceeded without a key pair; default AWS service access enabled |
| Connection method | EC2 Instance Connect in the web browser |
| Result | Launch succeeded; state Running; 3/3 status checks passed |

## Linux commands practised

