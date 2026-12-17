[Español](https://github.com/MATarg81) · **English**

# Matías Tula

**Linux Systems Administrator** · Santa Fe, Argentina · [LinkedIn](https://www.linkedin.com/in/matiastula/)

I manage Linux servers and networks for a hospital management platform. I also provide application support to healthcare professionals and administrative staff. I troubleshoot login and appointment scheduling issues and use SQL to investigate problems with imaging studies in PACS. When a fix requires code changes, I coordinate with the development team.

I migrated WildFly workloads from CentOS 7 to Rocky Linux 9 and handle patching, backups and TLS certificates.

I deployed Zabbix for monitoring, Wazuh for security event analysis and Ansible for automation. I also implemented Google Cloud Identity as the source of truth for identities and deployed FreeIPA.

I'm interested in network operations **(NOC)** and security alert analysis **(SOC)**. When I investigate an alert, I start by identifying which service is affected, who is experiencing the issue, and what evidence might explain it.

## Incident analysis

These two exercises use simulated data. Each walks through what I would check, what the evidence supports, and when I would escalate.

- **[NOC · The server responds, but the application returns 502](cases/noc.en.md)**  
  How to distinguish a connectivity issue from a failure between the proxy and the application.
- **[SOC · Failed SSH attempts followed by a successful login](cases/soc.en.md)**  
  How to reconstruct the timeline and check whether the login was authorized.

## Tools I've used

| Area | Technologies |
| --- | --- |
| Systems and automation | Rocky Linux, Bash, Ansible, systemd, Docker, Proxmox VE |
| Monitoring and metrics | Zabbix, Prometheus, Grafana |
| Security and identity | Wazuh, OpenCTI, Google Cloud Identity, FreeIPA |
| Networking and connectivity | MikroTik, WireGuard, OpenVPN, HAProxy |
| IT service management | GLPI, Jira |
| Databases and development | PostgreSQL, Git, JavaScript, React |
