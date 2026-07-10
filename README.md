# AWS Cloud Networking Lab

A hands-on cloud networking project built on AWS Free Tier demonstrating VPC segmentation, bastion host architecture, Security Group hardening, and NAT Gateway routing.

---

## Architecture Overview

```
Internet
    │
    ▼
Internet Gateway
    │
┌───┴──────────────────────────────────────┐
│  VPC  10.0.0.0/16                        │
│                                          │
│  ┌─────────────────────┐                 │
│  │  Public Subnet      │                 │
│  │  10.0.1.0/24        │                 │
│  │                     │                 │
│  │  ┌───────────────┐  │                 │
│  │  │  Bastion Host │  │                 │
│  │  │  (EC2)        │  │                 │
│  │  └───────┬───────┘  │                 │
│  │          │           │                 │
│  │  ┌───────┴───────┐  │                 │
│  │  │  NAT Gateway  │  │                 │
│  │  └───────────────┘  │                 │
│  └──────────┬──────────┘                 │
│             │ SSH (bastion SG ref only)   │
│  ┌──────────┴──────────┐                 │
│  │  Private Subnet     │                 │
│  │  10.0.2.0/24        │                 │
│  │                     │                 │
│  │  ┌───────────────┐  │                 │
│  │  │  Private EC2  │  │                 │
│  │  │  (no public   │  │                 │
│  │  │   IP)         │  │                 │
│  │  └───────────────┘  │                 │
│  └─────────────────────┘                 │
└──────────────────────────────────────────┘
```

---

## What I Built

A two-tier AWS network with strict traffic controls enforced at every layer:

- **VPC** (`10.0.0.0/16`) with a public and private subnet in the same Availability Zone
- **Bastion host** in the public subnet as the sole SSH entry point into the environment
- **Private EC2 instance** with no public IP, only reachable via the bastion
- **Security Groups** using SG-to-SG referencing to restrict lateral movement
- **Custom route tables** controlling north-south traffic flow per subnet
- **NAT Gateway** enabling outbound internet access from the private subnet without exposing it inbound

---

## Security Group Rules

### sg-bastion
| Direction | Type | Port | Source/Destination |
|-----------|------|------|--------------------|
| Inbound   | SSH  | 22   | My IP only (`/32`) |
| Outbound  | All  | All  | `0.0.0.0/0`        |

### sg-private
| Direction | Type | Port | Source/Destination |
|-----------|------|------|--------------------|
| Inbound   | SSH  | 22   | `sg-bastion` (SG reference) |
| Outbound  | All  | All  | `0.0.0.0/0`        |

> Using a Security Group ID as the source instead of an IP range means only instances belonging to `sg-bastion` can reach the private instance — regardless of IP changes.

---

## Route Tables

### public-rt (associated with public-subnet)
| Destination | Target |
|-------------|--------|
| `10.0.0.0/16` | local |
| `0.0.0.0/0`   | Internet Gateway |

### private-rt (associated with private-subnet)
| Destination | Target |
|-------------|--------|
| `10.0.0.0/16` | local |
| `0.0.0.0/0`   | NAT Gateway |

---

## How to Connect

**1. Load your key into the SSH agent (run once on your laptop):**
```bash
eval "$(ssh-agent -s)"
ssh-add lab-key.pem
```

**2. SSH into the bastion with agent forwarding:**
```bash
ssh -A -i lab-key.pem ec2-user@<bastion-public-ip>
```

**3. Hop to the private instance from the bastion:**
```bash
ssh ec2-user@10.0.2.x
```

No key file is needed on the bastion — `-A` forwards your local key transparently.

---

## Validation Tests

| Test | Expected Result | Confirms |
|------|----------------|----------|
| SSH directly to private instance from laptop | Timeout / connection refused | Network isolation working |
| SSH to bastion from unrecognized IP | Permission denied | SG inbound rule working |
| SSH bastion → private instance | Success | SG-to-SG referencing working |
| `curl -I https://google.com` from private instance | `HTTP/2 200` | NAT Gateway routing working |
| `curl http://169.254.169.254/latest/meta-data/public-ipv4` on private instance | No result | No public IP assigned |

---

## Key Concepts Demonstrated

- **Network segmentation** — isolating workloads into public/private tiers
- **Least-privilege access control** — SG rules scoped to minimum required access
- **Defense-in-depth** — multiple layers (no public IP + SG + route table) protecting the private instance
- **Stateful firewalling** — Security Groups automatically allow return traffic; no outbound rules needed for SSH replies
- **SSH agent forwarding** — private key never touches the bastion disk
- **NAT Gateway** — outbound-only internet access for private instances

---

## Tools & Technologies

**Cybersecurity:** Security Groups, SSH, Least-Privilege Access Control

**Systems & Networking:** AWS VPC, Route Tables, NAT Gateway, Internet Gateway, TCP/IP

**Virtualization & Tools:** AWS EC2, AWS CLI, Linux CLI

---

## Cost Notes

All EC2 usage falls within the AWS Free Tier (`t2.micro`, 750 hrs/month). The NAT Gateway incurs a small hourly charge (~$0.045/hr) — delete it after testing to avoid charges.

**Cleanup order:**
1. Delete NAT Gateway
2. Release Elastic IP
3. Stop EC2 instances
