<div align="center">
  <img src="./assets/hero.svg" alt="Oleksandr Vorobiov, Senior DevOps / SRE, Team Lead. 16 years in Linux infrastructure, 7 years on AWS, 4.5 years on Kubernetes" width="1200" style="max-width:100%;height:auto"/>
</div>

<div align="center">

[![Email](https://img.shields.io/badge/Email-vorobyevalex88%40gmail.com-0e5a6b?style=flat-square&logo=gmail&logoColor=white)](mailto:vorobyevalex88@gmail.com)
[![CV](https://img.shields.io/badge/CV-PDF-1d2329?style=flat-square&logo=readthedocs&logoColor=white)](./assets/Oleksandr_Vorobiov_CV.pdf)
![Location](https://img.shields.io/badge/Zaporizhzhia%2C_Ukraine-remote-5b6670?style=flat-square)

</div>

## 👨‍💻 About

I have worked in Linux infrastructure since 2010: first as a system administrator, in DevOps since 2019. I have spent seven years on AWS and four and a half on Kubernetes.

Today I lead the DevOps and SRE team at a B2B SaaS company and own its multi-region Kubernetes platform, GitOps and CI/CD, databases, monitoring and cloud cost. Part time, I build dev and production environments for a web studio's client projects on Hetzner and OVH.

Incidents are a regular part of my work. When something breaks, I get the service back first, then dig until the root cause is clear and make sure it does not happen again: a fix in code or configuration, a new alert, a runbook entry. Every incident gets a written report with the timeline, impact, root cause and follow-up actions. In 2026 I wrote more than 40 of them, covering OOM kills and disk pressure on Kubernetes nodes, message queue and cache failures, expired certificates and webshell uploads.

## 🎯 What I have done lately

| | Area | Work |
| :---: | --- | --- |
| 🧑‍🤝‍🧑 | Team | Lead the DevOps team: set priorities, plan the work, review changes, mentor the team |
| ☸️ | Platform | Run a multi-region production Kubernetes platform with dev and staging environments |
| 🗄️ | Databases | Planned and carried out a major database version upgrade across every production region |
| 📈 | Scaling | Split the largest production region in two and wrote the tooling that moved customers over |
| ⚙️ | Automation | Automated customer onboarding, from a ticket to a running environment |
| 🧩 | New services | Customer-facing portal, background job service in every region, AI service, change data capture into BI |
| 💰 | Cost | Database and application tuning, load balancer consolidation, node sizing, reserved capacity |
| 🔒 | Security | CVE patching, credential rotation, certificate management, incident response on client hosts |

## ⚡ At the terminal

<div align="center">
  <img src="./assets/terminal.svg" alt="Animated terminal: flux reconcile, kubectl rollout status, terraform plan and a new incident report. Example output." width="1000" style="max-width:100%;height:auto"/>
</div>

## 🏗️ How I build platforms

<div align="center">
  <img src="./assets/platform.svg" alt="Delivery path: Git with review, CI that builds, tests and scans, a registry of versioned images, GitOps, multi-region Kubernetes. Around it: edge, observability, data with replicas and backups, secrets, incidents." width="1200" style="max-width:100%;height:auto"/>
</div>

- 🔀 Every production change goes through Git and a review. No hand edits on a live cluster.
- 💾 A backup comes first, before any change to a config or a database.
- 🔐 Secrets live in a secret store. They never land in Git, in logs or in chat, and a rotation replaces the old value everywhere in one pass.
- 📏 Performance is judged by the median and p95, not by the single worst request.
- 🧯 Every incident gets a written report with the root cause and what changed afterwards.

## 📈 Career

<div align="center">
  <img src="./assets/career.svg" alt="Career timeline: System Administrator at NPK Iskra (2010), Unix System Administrator at Roma, Ltd (2014), Linux System Administrator at AMgrade (2017), Linux Administrator at Powercode (2018), Linux System Administrator at TrafficTerminal (2021), Senior DevOps / SRE and Team Lead at a B2B SaaS company plus part-time DevOps at a web studio (2022 to now)" width="1200" style="max-width:100%;height:auto"/>
</div>

## 🛠️ Stack

<table>
<tr>
<td valign="top" width="33%">

**☁️ Cloud**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Hetzner](https://img.shields.io/badge/Hetzner-D50C2D?style=flat-square&logo=hetzner&logoColor=white)
![OVH](https://img.shields.io/badge/OVHcloud-123F6D?style=flat-square&logo=ovh&logoColor=white)
![DigitalOcean](https://img.shields.io/badge/DigitalOcean-0080FF?style=flat-square&logo=digitalocean&logoColor=white)

</td>
<td valign="top" width="33%">

**📦 Containers and GitOps**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Flux](https://img.shields.io/badge/Flux-5468FF?style=flat-square&logo=flux&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)

</td>
<td valign="top" width="33%">

**🚀 Infrastructure as code and CI/CD**

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Puppet](https://img.shields.io/badge/Puppet-FFAE1A?style=flat-square&logo=puppet&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

</td>
</tr>
<tr>
<td valign="top" width="33%">

**🗄️ Databases and queues**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

</td>
<td valign="top" width="33%">

**📊 Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat-square&logo=zabbix&logoColor=white)
![Elastic](https://img.shields.io/badge/ELK%2FEFK-005571?style=flat-square&logo=elastic&logoColor=white)
![Graylog](https://img.shields.io/badge/Graylog-FF3633?style=flat-square&logo=graylog&logoColor=white)

</td>
<td valign="top" width="33%">

**🌐 Web, network and mail**

![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white)
![PHP-FPM](https://img.shields.io/badge/PHP--FPM-777BB4?style=flat-square&logo=php&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![OpenVPN](https://img.shields.io/badge/OpenVPN-EA7E20?style=flat-square&logo=openvpn&logoColor=white)
![Teleport](https://img.shields.io/badge/Teleport-512FC9?style=flat-square&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=flat-square&logo=mikrotik&logoColor=white)
![Postfix](https://img.shields.io/badge/Postfix%2C_Exim%2C_Dovecot-5b6670?style=flat-square)

</td>
</tr>
<tr>
<td valign="top" width="33%">

**🖥️ Virtualization and scripting**

![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![KVM](https://img.shields.io/badge/KVM-FF6600?style=flat-square&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white)
![LXD](https://img.shields.io/badge/LXD-E95420?style=flat-square&logo=linuxcontainers&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</td>
</tr>
</table>

## 🎓 Education and languages

Zaporizhzhia National Technical University, Specialist degree in Computer Networks and Systems, 2005 to 2010.

🇺🇦 Ukrainian and Russian: native. 🇬🇧 English: B1.
