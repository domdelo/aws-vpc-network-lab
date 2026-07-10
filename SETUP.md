# Lab Setup Guide

Step-by-step instructions to reproduce this AWS VPC networking lab from scratch. Estimated time: 1–2 hours.

## Prerequisites

- AWS account (Free Tier eligible)
- Terminal with SSH client (Mac/Linux built-in; Windows use Git Bash or WSL)
- Basic familiarity with the AWS Console

---

## Phase 1 — VPC Foundation

### 1. Create the VPC
1. AWS Console → search **VPC** → **Your VPCs** → **Create VPC**
2. Select **VPC only**
3. Name: `my-network-lab`
4. IPv4 CIDR: `10.0.0.0/16`
5. Click **Create VPC**

### 2. Create subnets

**Public subnet:**
1. Left sidebar → **Subnets** → **Create subnet**
2. VPC: `my-network-lab`
3. Name: `public-subnet`
4. Availability Zone: `us-east-1a` (or any)
5. IPv4 CIDR: `10.0.1.0/24`
6. Click **Create subnet**

**Private subnet:**
- Same steps, but:
- Name: `private-subnet`
- IPv4 CIDR: `10.0.2.0/24`
- Same AZ as the public subnet

### 3. Create and attach an Internet Gateway
1. Left sidebar → **Internet Gateways** → **Create internet gateway**
2. Name: `my-lab-igw` → **Create**
3. **Actions** → **Attach to VPC** → select `my-network-lab`

---

## Phase 2 — Route Tables

### 4. Public route table
1. Left sidebar → **Route Tables** → **Create route table**
2. Name: `public-rt`, VPC: `my-network-lab` → **Create**
3. **Routes** tab → **Edit routes** → **Add route**
   - Destination: `0.0.0.0/0`
   - Target: Internet Gateway → `my-lab-igw`
4. **Subnet associations** tab → **Edit** → select `public-subnet`

### 5. Private route table
1. Create route table, name: `private-rt`, same VPC
2. No extra routes yet (added in Phase 5)
3. Associate with `private-subnet`

---

## Phase 3 — Security Groups

### 6. Bastion Security Group
1. Left sidebar → **Security Groups** → **Create security group**
2. Name: `sg-bastion`, VPC: `my-network-lab`
3. Inbound rules → **Add rule:**
   - Type: SSH | Port: 22 | Source: **My IP**
4. Outbound rules: keep default (All traffic, `0.0.0.0/0`)
5. **Create security group**

### 7. Private EC2 Security Group
1. Create security group, name: `sg-private`, VPC: `my-network-lab`
2. Inbound rules → **Add rule:**
   - Type: SSH | Port: 22 | Source: **Custom** → select `sg-bastion`
3. Outbound: keep default
4. **Create security group**

---

## Phase 4 — EC2 Instances

### 8. Launch the bastion host
1. EC2 → **Launch instance**
2. Name: `bastion-host`
3. AMI: **Amazon Linux 2023** (Free Tier)
4. Instance type: `t2.micro`
5. Key pair: **Create new** → name `lab-key` → download `.pem` file
6. Network settings → **Edit:**
   - VPC: `my-network-lab`
   - Subnet: `public-subnet`
   - Auto-assign public IP: **Enable**
   - Security group: `sg-bastion`
7. **Launch instance**

### 9. Launch the private instance
Same steps, but:
- Name: `private-ec2`
- Subnet: `private-subnet`
- Auto-assign public IP: **Disable**
- Security group: `sg-private`
- Use the same `lab-key` key pair

### 10. Connect via SSH

```bash
# Set key permissions
chmod 400 lab-key.pem

# Load key into SSH agent
eval "$(ssh-agent -s)"
ssh-add lab-key.pem

# Connect to bastion with agent forwarding
ssh -A -i lab-key.pem ec2-user@<bastion-public-ip>

# From bastion, hop to private instance
ssh ec2-user@10.0.2.x
```

---

## Phase 5 — NAT Gateway

### 11. Create the NAT Gateway
1. VPC Console → **NAT Gateways** → **Create NAT gateway**
2. Availability mode: **Zonal**
3. Name: `my-nat-gw`
4. Subnet: `public-subnet`
5. Connectivity type: **Public**
6. Elastic IP allocation: **Automatic**
7. **Create NAT gateway** — wait ~2 minutes for status: **Available**

### 12. Update the private route table
1. **Route Tables** → select `private-rt`
2. **Routes** → **Edit routes** → **Add route**
   - Destination: `0.0.0.0/0`
   - Target: NAT Gateway → `my-nat-gw`
3. **Save changes**

### 13. Verify outbound connectivity
```bash
# From inside the private instance
curl -I https://google.com
# Expected: HTTP/2 200
```

---

## Cleanup (important — avoids charges)

Delete in this order:
1. **NAT Gateway** → VPC → NAT Gateways → Actions → Delete
2. **Elastic IP** → VPC → Elastic IPs → Actions → Release
3. **Stop EC2 instances** → EC2 → Instances → Instance state → Stop

> The NAT Gateway is the only resource that incurs hourly charges. Everything else stays within AWS Free Tier limits.
