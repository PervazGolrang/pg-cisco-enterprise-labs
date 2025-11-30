# Step 02 - ASA Configuration (Routed Mode with NAT and ACLs)

This step configures the ASA firewall in routed mode. It connects R-EDGE (outside) to CSW-HQ (inside), applies dynamic PAT, and sets up basic security policies for internal-to-external traffic.

---

## 1. ASA Interface Plan

| ASA Interface | Role     | Connected To | IP Address       | Security Level |
|---------------|----------|--------------|------------------|----------------|
| Gi0/1         | outside  | R-EDGE       | 192.0.2.1/30     | 0              |
| Gi0/0         | inside   | CSW-HQ       | 10.100.0.254/24  | 100            |

---

## 2. ASA Base Configuration

```bash
enable
# password is golrang1
hostname ASA
no names
!
interface GigabitEthernet0/1
 description "To R-EDGE"
 nameif outside
 security-level 0
 ip address 192.0.2.1 255.255.255.252
 no shut
!
interface GigabitEthernet0/0
 description "To CSW-HQ"
 nameif inside
 security-level 100
 ip address 10.100.0.254 255.255.255.0
 no shut
!
route outside 0.0.0.0 0.0.0.0 192.0.2.2
```

---

## 3. NAT/PAT Configuration

Dynamic PAT for all internal traffic using ASA’s outside interface IP:

```bash
object network ANY_INSIDE
 subnet 10.0.0.0 255.0.0.0
 nat (inside,outside) dynamic interface
```

---

## 4. Basic ACLs

Allow outbound traffic from inside:

```bash
access-list OUTBOUND extended permit ip any any
access-group OUTBOUND in interface inside
```

---

## 5. Inspection Policy (Default)

Ensuring the default inspection policy is beng applied:

```bash
policy-map global_policy
 class inspection_default
  inspect icmp
  inspect ipv6
  inspect http
```

---

## 6. Notes
- The ASA is not doing routing beyond inside-outside zones.
- PAT allows multiple internal hosts to share one public IP (192.0.2.1 via R-EDGE).
