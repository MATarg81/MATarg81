**Español** · [English](https://github.com/MATarg81/MATarg81/blob/main/README.en.md)

# Matías Tula

**Administrador de sistemas Linux** · Santa Fe, Argentina · [LinkedIn](https://www.linkedin.com/in/matiastula/)

Administro servidores Linux y redes para una plataforma de gestión hospitalaria. También doy soporte a profesionales de la salud y personal administrativo. Resuelvo problemas de acceso y de gestión de turnos, y uso consultas SQL para verificar incidencias con estudios de diagnóstico por imágenes en PACS. Cuando hace falta modificar la aplicación, coordino la resolución con el equipo de desarrollo.

Migré cargas de trabajo de WildFly de CentOS 7 a Rocky Linux 9 y me ocupo del parcheo, las copias de seguridad y los certificados TLS.

Implementé Zabbix para monitoreo, Wazuh para análisis de eventos de seguridad y Ansible para automatización. También implementé Google Cloud Identity como fuente de referencia para las identidades y desplegué FreeIPA.

Me interesan las operaciones de red **(NOC)** y el análisis de alertas de seguridad **(SOC)**. Cuando investigo una alerta, empiezo por determinar qué servicio está afectado, a quiénes alcanza el problema y qué evidencia tengo para explicarlo.

## Análisis de incidentes

Dos ejercicios con datos simulados. En cada caso explico qué revisaría, qué conclusiones permite sacar la evidencia y cuándo escalaría el incidente.

- **[NOC · El servidor responde, pero la aplicación devuelve un 502](https://github.com/MATarg81/MATarg81/blob/main/cases/noc.md)**  
  Cómo distinguir un problema de conectividad de una falla entre el proxy y la aplicación.
- **[SOC · Intentos fallidos de SSH seguidos de un acceso exitoso](https://github.com/MATarg81/MATarg81/blob/main/cases/soc.md)**  
  Cómo reconstruir la secuencia de eventos y verificar si el acceso estaba autorizado.

## Herramientas que usé

| Área | Tecnologías |
| --- | --- |
| Sistemas y automatización | Rocky Linux, Bash, Ansible, systemd, Docker, Proxmox VE |
| Monitoreo y métricas | Zabbix, Prometheus, Grafana |
| Seguridad e identidades | Wazuh, OpenCTI, Google Cloud Identity, FreeIPA |
| Redes y conectividad | MikroTik, WireGuard, OpenVPN, HAProxy |
| Gestión de servicios IT | GLPI, Jira |
| Bases de datos y desarrollo | PostgreSQL, Git, JavaScript, React |
