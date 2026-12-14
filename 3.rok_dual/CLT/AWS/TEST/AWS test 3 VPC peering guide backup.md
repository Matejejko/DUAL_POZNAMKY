# AWS test 3 – VPC peering guide

Dec 14, 2026 · @Matej

## Target state

The test is passed when EC2-1 in VPC-1's public subnet gets ping replies from EC2-2's private IP in VPC-2, through the peering connection.

*Diagram: Ping crosses the peering only with a pcx route on both sides (VPC-1 and VPC-2 joined by peering · routes and security groups)*

The two bold route lines are the ones the peering needs; drop either and ping times out.

| Resource | Where | Value |
| --- | --- | --- |
| VPC-1 | — | 172.16.0.0/24 |
| vpc-1-subnet-private | VPC-1 | 172.16.0.0/25 (.0–.127) |
| vpc-1-subnet-public | VPC-1 | 172.16.0.128/25 (.128–.255), auto-assign public IP on |
| IGW-1 | VPC-1 | attached |
| EC2-1 | public subnet | public IP, vpc1-sec-group |
| VPC-2 | — | 192.168.0.0/24 |
| vpc-2-subnet | VPC-2 | 192.168.0.0/24 |
| EC2-2 | vpc-2-subnet | no public IP, vpc-2-sec-group |
| Peering (pcx) | VPC-1 ↔ VPC-2 | status Active |

### Routes

| Route table | Used by | Destination | Target |
| --- | --- | --- | --- |
| RT-public | public subnet | 172.16.0.0/24 | local |
| RT-public | public subnet | 0.0.0.0/0 | IGW-1 |
| RT-public | public subnet | 192.168.0.0/24 | pcx |
| RT-private | private subnet | 172.16.0.0/24 | local (nothing else) |
| RT-vpc2 | vpc-2-subnet | 192.168.0.0/24 | local |
| RT-vpc2 | vpc-2-subnet | 172.16.0.0/24 | pcx |

### Security groups (inbound)

| Security group | VPC | Inbound rules |
| --- | --- | --- |
| vpc1-sec-group | VPC-1 | SSH 22, HTTPS 443, All ICMP – IPv4, all from 0.0.0.0/0 |
| vpc-2-sec-group | VPC-2 | All ICMP – IPv4 and SSH 22, from 172.16.0.0/24 |

Outbound stays at the default (All traffic) on both.

## Build steps

On every create screen, pick the right VPC in the dropdown. It defaults to the default VPC, and a resource created there breaks everything silently. Steps 10 and 11 are not on the task sheet, but nothing works without them.

1. **VPC-1**: VPC → Your VPCs → Create VPC → *VPC only* → name `VPC-1`, IPv4 CIDR `172.16.0.0/24`.
2. **Subnets**: Subnets → Create subnet → VPC-1.
   - `vpc-1-subnet-private`: `172.16.0.0/25`
   - `vpc-1-subnet-public`: `172.16.0.128/25`
   - Select the public subnet → Actions → Edit subnet settings → tick *Enable auto-assign public IPv4 address*.
3. **Route tables**: Route tables → Create route table → VPC-1, once as `RT-public` and once as `RT-private`. On each: Subnet associations → Edit subnet associations → tick its subnet.
4. **Security group**: Security groups → Create → VPC-1, name `vpc1-sec-group`. **Inbound** rules: SSH 22, HTTPS 443 and All ICMP – IPv4, each from `0.0.0.0/0`. Leave outbound alone.
5. **Internet gateway**: Internet gateways → Create `IGW-1` → Actions → Attach to VPC → VPC-1. Created is not attached.
6. **Default route**: RT-public → Routes → Edit routes → Add route `0.0.0.0/0` → Internet Gateway → IGW-1. RT-private gets nothing.
7. **EC2-1**: EC2 → Launch instance. Amazon Linux, t2.micro or t3.micro, key pair `vockey`. Network settings → Edit: VPC-1, public subnet, Auto-assign public IP *Enable*, select existing security group `vpc1-sec-group`.
8. **VPC-2**: Create VPC → *VPC only* → `VPC-2`, `192.168.0.0/24`. Then Subnets → Create subnet → VPC-2 → `vpc-2-subnet`, `192.168.0.0/24`.
9. **Peering**: Peering connections → Create peering connection. Requester VPC-1; My account, This Region; accepter VPC-2. Select it → Actions → **Accept request**. Status must read *Active*.
10. **Peering routes, both sides**:
    - RT-public → Edit routes → add `192.168.0.0/24` → Peering Connection → pcx-…
    - Route tables → Create route table → VPC-2, name RT-vpc2 → Subnet associations → tick vpc-2-subnet → Routes tab → Edit routes → add `172.16.0.0/24` → Peering Connection → pcx-…
11. **Security group for VPC-2**: Security groups → Create → **VPC-2**, name `vpc-2-sec-group`. **Inbound** rules: All ICMP – IPv4 and SSH 22, both from `172.16.0.0/24`.
12. **EC2-2**: EC2 → Launch instance. Amazon Linux, t2.micro or t3.micro, key pair `vockey`. Network settings → Edit: VPC-2, vpc-2-subnet, Auto-assign public IP *Disable*, select existing security group `vpc-2-sec-group`.

## Prove connectivity

One successful ping from EC2-1 to EC2-2 is enough: the reply has to travel back VPC-2 → VPC-1, so it proves routing in both directions.

1. EC2 → EC2-1 → Connect → EC2 Instance Connect → Connect.
2. Copy EC2-2's private IPv4 address from its Details tab.
3. On EC2-1, ping that single IP (never a CIDR range). Four replies received means the task is done.

```
ping -c 4 <EC2-2 private IP>
```

EC2-2's own Connect button fails with "i-… is not connected". That is expected: it has no public IP and VPC-2 has no internet gateway.

### Optional: ping back from EC2-2

This needs EC2-2 launched with key pair `vockey`.

**Get the key**

1. On the lab page (where you press Start Lab), click **AWS Details** at the top right.
2. Next to **SSH key**, click **Show**.
3. Select everything from `-----BEGIN RSA PRIVATE KEY-----` to `-----END RSA PRIVATE KEY-----` and copy it. Don't use Download PPK: that is PuTTY's format.

**Put it on EC2-1 and connect**

```
cat > key.pem        # paste with Ctrl+Shift+V; the key must appear on screen; then Enter and Ctrl+D
head -1 key.pem      # must print -----BEGIN RSA PRIVATE KEY-----
chmod 400 key.pem
ssh -i key.pem ec2-user@<EC2-2 private IP>
ping -c 4 <EC2-1 private IP>
ping -c 2 8.8.8.8    # must fail: VPC-2 has no internet
```
