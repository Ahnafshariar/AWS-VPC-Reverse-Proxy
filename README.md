# 🔐 AWS VPC — Web App in a Private Subnet Behind an NGINX Reverse Proxy

> A secure AWS environment that hosts a Node.js web application (my **FIFA World Cup 2026 tracker**) on a **private** EC2 instance with no public IP, and exposes it to users through an **NGINX reverse proxy** in a **public** subnet. Outbound access for the private instance runs through a NAT Gateway, and all administration is done over **AWS Systems Manager Session Manager** — no bastion host, no open SSH to the app.

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![VPC](https://img.shields.io/badge/VPC-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)
![SSM](https://img.shields.io/badge/SSM%20Session%20Manager-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2EA043?style=flat-square)

---

## 1. Executive Summary

This project designs and deploys a segmented AWS environment: a Node.js application runs on a private EC2 instance, and public traffic reaches it only through an NGINX reverse proxy on a separate public instance. The build uses Amazon VPC, public and private subnets, an Internet Gateway, a NAT Gateway, route tables, security groups, an IAM role, and AWS Systems Manager Session Manager. The goal is to demonstrate secure network segmentation, controlled internet exposure, and operational access without a bastion host.

The application deployed here is my own **World Cup 2026 match tracker** (Node.js/Express, live data, Server-Sent Events), running under PM2 on the private instance.

## 2. Objective and Scope

Deploy the application on an EC2 instance inside a private subnet and make it reachable through an NGINX reverse proxy on a public EC2 instance. Provide secure outbound access for the private instance via a NAT Gateway, and administrative access via Session Manager. This report covers the approach, configuration, and verification evidence.

---

## 3. Architecture

```mermaid
flowchart TB
    User["🌍 Internet User"] -->|HTTP :80| IGW["🚪 Internet Gateway"]
    IGW --> PUB["🟢 Public Subnet 10.0.0.0/20"]
    PUB --> PROXY["🔁 NGINX Reverse Proxy<br/>(public EC2, public IP)"]
    PROXY -->|"app port 3000, private network"| APP["⚙️ WC Tracker via PM2<br/>(private EC2, NO public IP)"]
    APP --> PRIV["🔒 Private Subnet 10.0.128.0/20"]
    APP -.->|outbound updates| NAT["🌐 NAT Gateway"]
    NAT --> IGW
    Admin["👤 Admin"] -.->|SSM Session Manager<br/>no SSH, no bastion| APP

    style User fill:#1e3a8a,stroke:#60a5fa,color:#fff
    style PROXY fill:#064e3b,stroke:#10b981,color:#fff
    style APP fill:#7f1d1d,stroke:#ef4444,color:#fff
    style NAT fill:#1f2937,stroke:#36BCF7,color:#fff
```

| Flow | Path |
|------|------|
| **User traffic** | Internet → IGW → public NGINX → (private network) → app on private EC2 |
| **Private outbound** | App → NAT Gateway → IGW → internet (for `apt` / `npm`) |
| **Administration** | Engineer → SSM Session Manager → private EC2 (no inbound SSH to the app) |

## 4. AWS Resources Used

Amazon VPC · public subnet · private subnet · Internet Gateway · NAT Gateway · public route table · private route table · public EC2 (NGINX) · private EC2 (application) · security groups · IAM role for Systems Manager · SSM Session Manager.

---

## 5. Implementation

### 5.1 VPC
A custom VPC provides isolated networking for the environment.

- **Name:** `Project04-Ahnaf-VPC`
- **IPv4 CIDR:** `10.0.0.0/16`
- **DNS hostnames / resolution:** Enabled


![VPC settings](images/image.png)

![VPC settings](images/image-1.png)

### 5.2 Subnets
Two tiers of subnets — public for the proxy, private for the application.

| Subnet  | Purpose            | CIDR Block                    | Availability Zone     | Auto-assign Public IP |
|---------|--------------------|-------------------------------|-----------------------|-----------------------|
| Public  | Reverse proxy (NGINX) | `10.0.0.0/20`, `10.0.16.0/20` | us-east-1a, us-east-1b | Enabled |
| Private | Application server | `10.0.128.0/20`, `10.0.144.0/20` | us-east-1a, us-east-1b | Disabled |


![Subnet configuration](images/image-2.png)

### 5.3 Internet Gateway, NAT Gateway, and Route Tables
An Internet Gateway gives the public subnet internet access; a NAT Gateway in the public subnet gives the private instance **outbound-only** access.

| Route Table         | Associated Subnet | Key Route     | Target           |
|---------------------|-------------------|---------------|------------------|
| Public Route Table  | Public Subnet     | `0.0.0.0/0`   | Internet Gateway |
| Private Route Table | Private Subnet    | `0.0.0.0/0`   | NAT Gateway      |

![IGW, NAT, and route tables](images/image-3.png)

### 5.4 Security Groups
Configured on the principle of least privilege.

| Instance    | Inbound Rules                                             | Outbound |
|-------------|----------------------------------------------------------|----------|
| Public EC2  | HTTP `80` from `0.0.0.0/0`; (optional) SSH `22` from **My IP** only | All |
| Private EC2 | App port `3000` from the **public EC2's security group** only; no public inbound | All (via NAT) |

> The private instance never accepts traffic from the internet — only from the proxy's security group. Referencing the proxy **security group** as the source (rather than an IP) keeps the rule correct even if the proxy's IP changes.

![Security groups](images/image-4.png)


### 5.5 Public EC2 Instance (Reverse Proxy)
- **Name:** `Project04-Ahnaf-EC2`
- **AMI:** Ubuntu Server · **Type:** `t3.micro` · **Subnet:** Public · **Public IP:** Yes

![Public EC2 launch](images/image-5.png)
![Public EC2 launch](images/image-6.png)

### 5.6 Private EC2 Instance (Application)
- **Name:** `Project04-Ahnaf-App-Server`
- **AMI:** Ubuntu Server · **Type:** `t3.micro` · **Subnet:** Private · **Public IP:** None
- **IAM instance profile:** `Role-Ahnaf-IAM` (for Session Manager)

![Private EC2 launch](images/image-7.png)
![Private EC2 launch](images/image-8.png)
![alt text](images/image-9.png)

### 5.7 Application Deployment on the Private EC2
Connect over Session Manager (no SSH), then deploy the World Cup tracker under PM2. Outbound package installs reach the internet through the NAT Gateway.

![alt text](images/image-10.png)

```bash
# install runtime
sudo apt update && sudo apt install -y nodejs npm git
sudo npm install -g pm2

# clone and install the app
git clone https://github.com/Ahnafshariar/wc2026-tracker.git
cd wc2026-tracker
npm ci --omit=dev

# run under PM2 (single fork instance — the app keeps live state in memory
# and streams via SSE, so it must NOT run in cluster mode)
pm2 start ecosystem.config.js
pm2 save


# verify locally on the app port
curl http://localhost:3000/api/health
```

![alt text](images/image-11.png)
```
# verify from the public subnet
curl http://<Private-IP>:3000/api/health
```
![alt text](images/image-12.png)

### 5.8 NGINX Reverse Proxy Configuration
On the public instance, NGINX listens on port 80 and forwards to the private instance on the app port over the VPC's private network. Full file: [`nginx/reverse-proxy.conf`](nginx/reverse-proxy.conf).

```bash
sudo apt install -y nginx
sudo rm -f /etc/nginx/sites-enabled/default
sudo nano /etc/nginx/sites-available/wc-app     # paste the config
sudo ln -s /etc/nginx/sites-available/wc-app /etc/nginx/sites-enabled/wc-app
sudo nginx -t
sudo systemctl restart nginx
```

```nginx
server {
    listen 80;
    server_name your-domain-or-public-ip;

    location / {
        proxy_pass http://<PRIVATE_INSTANCE_IP>:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

> **Key detail:** `proxy_pass` must target the app's real port (`:3000`). Omitting the port makes NGINX default to `:80` and return `502 Bad Gateway`. Because the tracker uses Server-Sent Events, the `/api/stream` block disables buffering and extends the read timeout so live updates flow through in real time.



### 5.9 AWS Systems Manager (SSM)
The private instance is managed without a bastion host. This requires the IAM role `Role-Ahnaf-IAM` with the AWS-managed policy **`AmazonSSMManagedInstanceCore`** attached (trust policy in [`iam/ec2-ssm-trust-policy.json`](iam/ec2-ssm-trust-policy.json)). The SSM Agent ships with Ubuntu, and the instance reaches SSM outbound through the NAT Gateway.

```bash
# from your workstation (or the proxy), open a shell on the private instance
aws ssm start-session --target i-<private-instance-id> --region us-east-1 --profile <Profile-name>
```

> The instance profile supplies temporary credentials automatically — there's no need to run `aws configure` or place long-lived access keys on the instance.



---

## 6. Testing and Verification

**Networking** — VPC, public/private subnets, IGW, NAT Gateway, and route tables all created and associated correctly.

**EC2** — both instances running; the private instance has no public IP; security groups enforce the intended access.

**Application & reverse proxy** — the app runs on the private instance; NGINX forwards traffic; the site is reachable via the public instance's IP; direct access to the private instance from the internet is blocked.

```bash
# from the public proxy → private app over the private network
curl http://<private-app-server-ip:3000>/api/health

# from anywhere → proxy → app
curl http://<public-ec2-ip>/api/health
```

![alt text](images/image-13.png)




**SSM** — Session Manager connects successfully and runs commands on the private instance, with no bastion host or inbound SSH.

---

## 7. Security Notes & Hardening

**Strengths**
- Network segmentation — the app has no public IP and is unreachable from the internet.
- Least privilege — the app port is reachable only from the proxy's security group.
- No bastion, no inbound SSH to the app; Session Manager sessions are logged in CloudTrail.
- Role-based credentials — the instance uses an IAM role, not stored keys.

**To harden further**
- **Add TLS.** Terminate HTTPS at the proxy (ACM + a load balancer, or Certbot) — an open 443 without a certificate serves nothing.
- **Run the app as a non-root user** and add a host firewall (`ufw`).
- **Enable `unattended-upgrades`** on both instances.
- **Cost:** the NAT Gateway bills hourly plus per-GB — delete it (and release the Elastic IP) when the lab is done.
- **Redact screenshots** — scrub the AWS account ID, email, public IPs, and instance IDs before publishing.

## 8. Conclusion

This project delivers a secure AWS reverse-proxy architecture: a public NGINX server forwards traffic to a Node.js application isolated on a private EC2 instance, with outbound access via NAT and administration via Session Manager instead of a bastion host. It satisfies the requirements for networking, deployment, validation, and documentation — using my own World Cup 2026 tracker as the deployed workload.

> Infrastructure-as-code automation for this build comes later in the course; this repo documents the manual process first.

---

*Built by Md Ahnaf Shariar · Toronto, ON · Security · Networking · DevOps*
