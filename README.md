# Cloud infrastructure lab

**Status: Planned; not yet deployed.**

## Goal
Design a small AWS VPC with private and public subnets and least-privilege access.

## Proposed design
- VPC: 10.20.0.0/16
- Public subnet: 10.20.1.0/24
- Private subnet: 10.20.2.0/24
- Public route table: internet gateway route; private route table: no direct internet gateway route.
- Security groups: no unrestricted inbound SSH or RDP.

## Validation plan
Inspect routes, subnet associations and security group rules. Document expected versus observed reachability. Start with a diagram; deploy only after reviewing costs, configuring budget alerts and understanding cleanup. Budget alerts do not cap spending. Delete chargeable resources after testing.

---
Part of the [Anurag Ponugoti technical portfolio](https://github.com/AnuragPonugoti). AI-assisted learning material; deployment and testing pending.
