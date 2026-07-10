# Security Findings & Observations

A log of security behaviors observed during lab testing. Documents what was allowed, what was blocked, and the controls responsible for each outcome.

---

## Environment

| Component | Value |
|-----------|-------|
| VPC CIDR | `10.0.0.0/16` |
| Public subnet | `10.0.1.0/24` |
| Private subnet | `10.0.2.0/24` |
| Bastion host | `10.0.1.x` (public IP assigned) |
| Private EC2 | `10.0.2.135` (no public IP) |

---

## Finding 1 — Direct SSH to private instance is blocked

**Test:** Attempted SSH from local machine directly to private instance private IP (`10.0.2.135`)

**Result:** Connection timed out — no response

**Control responsible:**
- Private instance has no public IP assigned, making it unreachable from the internet
- `sg-private` inbound rules only allow SSH from `sg-bastion` (Security Group reference), not from any external IP
- Private route table has no route to an Internet Gateway, so inbound internet traffic has no path

**Assessment:** Network isolation is functioning as intended. Three independent controls each prevent direct access — this is defense-in-depth.

---

## Finding 2 — SSH access via bastion host succeeds

**Test:** SSH to bastion host public IP, then SSH from bastion to private instance private IP using agent forwarding

**Result:** Successfully reached private instance shell

**Command used:**
```bash
ssh -A -i lab-key.pem ec2-user@<bastion-public-ip>
ssh ec2-user@10.0.2.135
```

**Control responsible:**
- `sg-bastion` allows inbound SSH from authorized IP only
- `sg-private` allows inbound SSH from `sg-bastion` Security Group ID
- SSH agent forwarding (`-A`) used — private key never written to bastion disk

**Assessment:** Jump host access working correctly. SG-to-SG referencing ensures only instances in `sg-bastion` can reach the private tier, regardless of IP address changes.

---

## Finding 3 — Outbound internet blocked from private instance (pre-NAT)

**Test:** Ran `curl -I https://google.com` from inside private instance before NAT Gateway was configured

**Result:**
```
curl: (28) Failed to connect to google.com port 443 after 134662 ms
```

**Control responsible:**
- Private route table had no `0.0.0.0/0` route at this stage
- Without a route to a NAT Gateway or IGW, outbound traffic had no path out of the VPC

**Assessment:** Confirms that route tables are the mechanism controlling outbound traffic, not just Security Groups. A missing route is as effective as a firewall deny.

---

## Finding 4 — Outbound internet accessible via NAT Gateway (post-NAT)

**Test:** Ran `curl -I https://google.com` from private instance after NAT Gateway and route table update

**Result:**
```
HTTP/2 200
```

**Control responsible:**
- NAT Gateway deployed in public subnet with Elastic IP
- Private route table updated: `0.0.0.0/0 → NAT Gateway`
- NAT translates private instance's source IP to the Elastic IP for outbound requests, then returns responses — without exposing the instance to inbound connections

**Assessment:** NAT Gateway provides outbound-only internet access. The private instance can initiate connections outbound but remains unreachable from the internet inbound.

---

## Finding 5 — Security Groups are stateful

**Observation:** No explicit outbound SSH rule was required on `sg-bastion` for the SSH reply traffic to reach the local machine.

**Explanation:** AWS Security Groups track connection state. When an inbound SSH connection is permitted, the return packets are automatically allowed without a matching outbound rule. This is distinct from Network ACLs (NACLs), which are stateless and require explicit rules in both directions.

**Assessment:** Stateful firewalling reduces rule complexity and eliminates a common misconfiguration vector (forgetting to allow return traffic).

---

## Summary Table

| Test | Result | Primary Control |
|------|--------|----------------|
| Direct SSH to private instance | Blocked | No public IP + sg-private rules + no IGW route |
| SSH via bastion jump host | Allowed | sg-bastion + sg-private SG reference |
| Outbound internet (pre-NAT) | Blocked | No route in private-rt |
| Outbound internet (post-NAT) | Allowed | NAT Gateway + private-rt route |
| Inbound to private instance via NAT | Blocked | NAT is outbound-only by design |

---

## Key Takeaways

- **Defense-in-depth works** — multiple independent controls (no public IP, SG rules, route tables) each individually prevent unauthorized access
- **Route tables and Security Groups serve different purposes** — SGs filter traffic at the instance level; route tables determine whether a path exists at all
- **SG-to-SG referencing is more robust than IP-based rules** — source IP of the bastion can change; the SG membership cannot be spoofed
- **NAT Gateway is asymmetric by design** — outbound sessions can be initiated from private instances, but no inbound sessions can be established from the internet
