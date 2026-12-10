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


**CIDR note:** A `/28` subnet contains 16 total IPv4 addresses. AWS reserves 5 addresses in every subnet, leaving 11 usable IPv4 addresses for resources. The subnet CIDR must be contained within the VPC CIDR 
