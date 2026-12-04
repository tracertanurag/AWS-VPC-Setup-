# AWS-VPC-Setup-and-Internet-Gateway-Configuration
A hands-on AWS networking lab demonstrating how to create a custom Virtual Private Cloud (VPC), add a subnet, create and attach an Internet Gateway (IGW), and configure a route table so that the subnet can route internet-bound traffic through the IGW.



> **Region shown in the lab:** Asia Pacific (Mumbai) — `ap-south-1`  
> **VPC name:** `VPC_test`  
> **VPC IPv4 CIDR:** `192.168.0.0/20`  
> **Subnet name:** `subnet_test`  
> **Subnet IPv4 CIDR:** `192.168.0.0/28`  
> **Availability Zone:** `ap-south-1a`  
> **Internet Gateway name:** `Gateway_test`

## 1. Objective

Build the basic network foundation for an AWS workload and understand how these resources work together:

- **VPC:** A logically isolated virtual network in an AWS Region.
- **Subnet:** A range of IP addresses inside a VPC, placed in one Availability Zone.
- **Internet Gateway:** A horizontally scaled, redundant VPC component that enables communication between a VPC and the internet when routing and addressing are configured correctly.
- **Route table:** A set of rules that determines where network traffic from associated subnets is directed.

## 2. Lab topology

```text
                    Internet
                        |
                Internet Gateway
                  Gateway_test
                        |
              Route table (main)
        192.168.0.0/20  -> local
        0.0.0.0/0       -> Internet Gateway
                        |
        +--------------------------------+
        | VPC_test                       |
        | CIDR: 192.168.0.0/20           |
        |                                |
        |  +--------------------------+  |
        |  | subnet_test              |  |
        |  | AZ: ap-south-1a          |  |
        |  | CIDR: 192.168.0.0/28     |  |
        |  +--------------------------+  |
        +--------------------------------+
```

The diagram represents the intended configuration from this lab. The route table screenshot shows the main route table and its local route plus the newly entered default route.

## 3. Step-by-step implementation

### Step 1 — Create the VPC

1. Open the **Amazon VPC** console.
2. Select **Your VPCs** from the left navigation pane.
3. Choose **Create VPC**.
4. Enter a name tag: `VPC_test`.
5. Set the IPv4 CIDR block to `192.168.0.0/20`.
6. Create the VPC.

The VPC CIDR defines the private IPv4 address range available for subnets in this VPC. The `/20` block contains 4,096 IPv4 addresses (`192.168.0.0` through `192.168.15.255`).

![VPC and resource map] <img width="1912" height="866" alt="01-vpc-created-resource-map" src="https://github.com/user-attachments/assets/af847d32-2882-44bb-a343-d9404e17957b" />


The resource map shows `VPC_test`, its subnet, route table, and network connection. The VPC ID visible in the screenshot is `vpc-06c8857e8b57ba09c`.

### Step 2 — Open the Subnets page

1. In the VPC console, choose **Subnets**.
2. Select **Create subnet**.
3. Choose the custom VPC `VPC_test` (`192.168.0.0/20`) from the VPC selector.

![Subnet list]  <img width="1916" height="548" alt="02-subnets-list" src="https://github.com/user-attachments/assets/8de5872a-7437-4117-8613-8ba97f668d33" />


![Select the custom VPC]  <img width="1891" height="508" alt="03-select-vpc-for-subnet" src="https://github.com/user-attachments/assets/68a76ce4-b6bf-4792-8f3b-45c02a0a76a1" />


### Step 3 — Configure the subnet

Enter the following values:

| Setting | Value |
|---|---|
| VPC | `VPC_test` |
| Subnet name | `subnet_test` |
| Availability Zone | `ap-south-1a` |
| IPv4 VPC CIDR block | `192.168.0.0/20` |
| IPv4 subnet CIDR block | `192.168.0.0/28` |

Then choose **Create subnet**.

![Subnet settings] <img width="1905" height="847" alt="04-configure-subnet" src="https://github.com/user-attachments/assets/b1061d52-eeda-4f0c-b7a5-02d1eafd1ddc" />


![Subnet CIDR and Name tag] <img width="1917" height="835" alt="05-subnet-cidr-and-tag" src="https://github.com/user-attachments/assets/412c7df9-f7e7-4a2e-af68-415ba35fab4e" />


**CIDR note:** A `/28` subnet contains 16 total IPv4 addresses. AWS reserves 5 addresses in every subnet, leaving 11 usable IPv4 addresses for resources. The subnet CIDR must be contained within the VPC CIDR and must not overlap another subnet in the same VPC.

### Step 4 — Create an Internet Gateway

1. In the VPC console, select **Internet gateways**.
2. Choose **Create internet gateway**.
3. Enter the name tag `Gateway_test`.
4. Choose **Create internet gateway**.

![Internet Gateways page] <img width="1912" height="563" alt="06-internet-gateway-list" src="https://github.com/user-attachments/assets/2cd00945-f3cf-41b2-a744-0edfb7d9d0d3" />


![Create Internet Gateway] <img width="1915" height="617" alt="07-create-internet-gateway" src="https://github.com/user-attachments/assets/39dab4d6-0966-4a4b-b5e4-94839b35f36a" />


An Internet Gateway is created separately from a VPC. Creating it does not automatically attach it to the VPC or make a subnet public.

### Step 5 — Attach the Internet Gateway to the VPC

1. Select `Gateway_test` in the Internet Gateways page.
2. Open **Actions** and choose **Attach to a VPC**.
3. Select `VPC_test` (`vpc-06c8857e8b57ba09c`).
4. Choose **Attach internet gateway**.

![Attach Internet Gateway to VPC] <img width="1910" height="843" alt="08-attach-internet-gateway" src="https://github.com/user-attachments/assets/c63f8e32-93a8-421d-b930-b65a938f81cc" />


After attachment, the Internet Gateway state should show **Attached** and the VPC ID should be the custom VPC.

### Step 6 — Add an internet route to the route table

1. Open **Route tables** in the VPC console.
2. Select the route table associated with `VPC_test`.
3. Open the **Routes** tab and choose **Edit routes**.
4. Keep the existing local route for the VPC CIDR.
5. Add a route with:
   - **Destination:** `0.0.0.0/0`
   - **Target:** Internet Gateway — select `Gateway_test`.
6. Choose **Save changes**.

![Route table details] <img width="1901" height="646" alt="09-route-table-details" src="https://github.com/user-attachments/assets/7c64239b-501d-432b-b2ac-f746523e4eb3" />


![Add default route to Internet Gateway] <img width="1913" height="477" alt="10-add-default-route" src="https://github.com/user-attachments/assets/9623d6f6-2418-406c-90a5-8b8dee83864a" />


The route table should contain these two IPv4 routes:

| Destination | Target | Purpose |
|---|---|---|
| `192.168.0.0/20` | `local` | Allows communication within the VPC CIDR. |
| `0.0.0.0/0` | `igw-...` (`Gateway_test`) | Sends traffic for destinations outside the VPC through the Internet Gateway. |

The route table screenshot shows the main route table. A main route table applies to subnets in the VPC that do not have an explicit route-table association. For a production setup, explicitly associate the intended subnet with the intended route table so the design is clear and easy to audit.

## 4. What makes a subnet public?

A subnet is considered public when its associated route table has a route to an Internet Gateway, typically `0.0.0.0/0 -> igw-...` for IPv4. However, a route alone does not guarantee that an EC2 instance can communicate with the internet.

For an EC2 instance to have direct IPv4 internet connectivity, check all of the following:

1. The subnet is associated with the route table containing the default route to the attached Internet Gateway.
2. The EC2 instance has a public IPv4 address or Elastic IP.
3. The instance security group allows the required traffic. For example, outbound HTTPS (TCP 443) for package downloads or updates.
4. The network ACL allows the required inbound and outbound traffic, including return traffic.
5. The operating system firewall and application configuration permit the traffic.

The subnet creation screen in this lab shows the auto-assign public IPv4 setting enabled in the subnet configuration/listing. Verify that this setting is enabled on the actual subnet you intend to use if you want newly launched instances to receive public IPv4 addresses automatically. It does not assign a public IP to instances that already exist.

## 5. Important concepts to remember

- A VPC is regional; a subnet belongs to one Availability Zone.
- A subnet CIDR must fit inside the VPC CIDR and cannot overlap another subnet in the VPC.
- An Internet Gateway is attached to a VPC, not directly to an individual subnet or EC2 instance.
- A route table controls traffic routing. The `local` route is created automatically for the VPC CIDR.
- `0.0.0.0/0` means all IPv4 destinations not matched by a more specific route.
- A public subnet does not mean every resource in it is automatically exposed to the internet. Public IP addressing, security groups, network ACLs, and host firewalls still matter.
- An Internet Gateway supports internet connectivity for resources with public addressing and appropriate routes; it is not a firewall.
- For IPv6 internet routing, a separate IPv6 route (commonly `::/0`) and appropriate IPv6 addressing/security rules are needed. This lab demonstrates IPv4 only.

## 6. Validation checklist

- [ ] `VPC_test` exists with CIDR `192.168.0.0/20`.
- [ ] `subnet_test` exists in `ap-south-1a` with CIDR `192.168.0.0/28`.
- [ ] `Gateway_test` exists.
- [ ] `Gateway_test` is attached to `VPC_test`.
- [ ] The intended subnet is associated with the route table containing the default route.
- [ ] The route table contains `192.168.0.0/20 -> local`.
- [ ] The route table contains `0.0.0.0/0 -> Gateway_test`.
- [ ] If testing an EC2 instance, it has a public IPv4 address and suitable security group/NACL rules.

## 7. Troubleshooting quick checks

| Symptom | What to check |
|---|---|
| EC2 instance cannot access the internet | Default route, route-table association, IGW attachment, public IPv4 address, security group, NACL, and host firewall. |
| Internet Gateway is detached | Attach the IGW to the correct VPC. |
| Cannot create the subnet | Confirm the subnet CIDR is inside the VPC CIDR and does not overlap another subnet. |
| Instance has no public IPv4 address | Check subnet auto-assign public IPv4 setting or assign an Elastic IP where appropriate. |
| Route is not taking effect | Confirm the route is saved and the subnet uses that route table. |

## 8. Suggested next lab

Launch a small EC2 instance in `subnet_test`, confirm that it receives a public IPv4 address, and test outbound connectivity. Then review the security group and network ACL behavior. For a more secure architecture, create a separate private subnet and use a NAT Gateway for private-subnet outbound IPv4 internet access rather than assigning public IP addresses to private instances.

---

**Lab scope:** This guide documents the VPC, subnet, Internet Gateway, attachment, and route-table steps visible in the supplied AWS Console screenshots. EC2 deployment and connectivity testing are suggested follow-up exercises, not steps demonstrated in these screenshots.
