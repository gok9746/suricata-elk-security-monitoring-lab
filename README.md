# Suricata + ELK Security Monitoring Lab (SIEM Pipeline)

A hands-on SOC-style lab that builds an end-to-end security monitoring pipeline using:

- **Suricata** (IDS/IPS) for network threat detection  
- **Filebeat** for log shipping  
- **Logstash** for parsing/forwarding  
- **Elasticsearch** for indexing/storage  
- **Kibana** for dashboards and investigation

## Architecture

**Traffic / Attacks → Suricata (eve.json) → Filebeat → Logstash → Elasticsearch → Kibana**

See: `docs/architecture.md`

## What this project demonstrates (Recruiter-focused)

- IDS deployment + alert generation (**Suricata**)
- SIEM-style log pipeline design (**Beats → Logstash → Elasticsearch**)
- Security event investigation with dashboards (**Kibana**)
- Practical attack simulations (port scans / web attacks) and detection validation

## Repository Contents

- `config/suricata.yaml` — Suricata configuration  
- `config/rules/local.rules` — custom/local detection rules  
- `config/filebeat.yml` — Filebeat input + output configuration  
- `config/logstash.conf` — Logstash pipeline config  
- `docs/architecture.md` — architecture notes  
- `screenshots/` — evidence (services running, alerts, dashboards)

> Note: Large upstream Suricata rulesets are intentionally **not committed** to avoid GitHub secret-scanner false positives.
> This repo focuses on configuration, pipeline setup, and custom rules.

## Lab Evidence (Screenshots)

### Docker / Containers
**Container(s) running**
![Containers Running](screenshots/container_running.png)

**Docker status**
![Docker Status](screenshots/docker_status.png)

### ELK + Logstash Pipeline
**Logstash pipeline config**
![Logstash 1](screenshots/logstash_1.png)
![Logstash 2](screenshots/logstash_2.png)
![Logstash 3](screenshots/logstash_3.png)

### Suricata + Filebeat Services
**Suricata service status**
![Suricata Status](screenshots/suricata_status.png)

**Filebeat service status**
![Filebeat Status](screenshots/filebeat.png)
![Filebeat Status 2](screenshots/filebeat%202.png)

### Kibana Visualization
**Kibana showing visualized logs**
![Kibana Visualization](screenshots/kibana_visualized.png)

### Attack Simulation Proof
**Nmap activity**
![Nmap](screenshots/nmap.png)

**SQL Injection activity**
![SQL Injection](screenshots/sql_injection.png)

**XSS activity**
![XSS](screenshots/xss.png)

### Target Application
**OWASP Juice Shop running**
![Juice Shop](screenshots/juiceshop.png)

## Detection validation: attack simulations mapped to MITRE ATT&CK

I validated the pipeline by running controlled attack simulations against a lab target (OWASP Juice Shop) and confirming that Suricata detected the activity and that the resulting alerts were visible and investigable in Kibana.

| Simulation | What Suricata / Kibana showed | MITRE ATT&CK technique |
|---|---|---|
| Nmap port scanning | Burst of connection attempts across multiple ports from a single source; Suricata scan-related alerts correlated in Kibana by source address and time window | T1046 Network Service Discovery |
| SQL injection attempts against Juice Shop | HTTP requests containing SQL injection patterns in parameters; Suricata web-attack alerts with the target URL and payload visible in the event detail | T1190 Exploit Public-Facing Application |
| Cross-site scripting (XSS) attempts | HTTP requests carrying script payloads; Suricata alerts on suspicious user input, investigated against the Juice Shop application logs | T1190 Exploit Public-Facing Application |

## How I triage an alert in this lab

1. Start from the Suricata alert: signature, source and destination, timing, and severity.
2. Correlate in Kibana with surrounding events from the same hosts and time window — is this one event or part of a sequence?
3. Check for a benign explanation first: known services, expected traffic, or my own test activity.
4. Classify the event (genuine detection / benign / needs more telemetry) and write down the evidence the decision rests on.
5. Note what additional telemetry would have made the call faster — for example endpoint process data, which this network-focused lab does not collect.

## What this lab taught me

- Alert volume is not alert value: most alerts only become meaningful after correlation.
- A short, evidence-based triage note is what makes a detection useful to the next analyst.
- Network telemetry alone leaves gaps; endpoint (EDR-style) data is the next layer I plan to add.

## How to run (high level)

## Setup (high level)

Full configuration is in `config/` (Suricata, Filebeat and Logstash) and the ELK services are defined in `docker-compose.yml`.

### 1) Start ELK (Docker)

```bash
docker compose up -d
docker ps
```

### 2) Start Suricata

```bash
sudo systemctl start suricata
sudo systemctl status suricata --no-pager
```

### 3) Start Filebeat

```bash
sudo systemctl start filebeat
sudo systemctl status filebeat --no-pager
```

### 4) Verify in Kibana

Open Kibana and confirm Suricata events are arriving and visualised, as shown in the screenshots above. Run a controlled test (for example an Nmap scan against the lab target) and confirm the resulting alert is visible and investigable.
