### Maxime Noel

DevOps & Platform Automation Engineer based in Tauranga, New Zealand. 

I build internal tooling, CI/CD pipelines, and Infrastructure-as-Code to remove manual bottlenecks and speed up software delivery. Currently working at **SUSE**, where my focus spans Linux release infrastructure, cloud automation (AWS/Azure), and Kubernetes validation.

#### What I've been building
* **Open-Source Infrastructure (`uyuni-project/sumaform`):** Top 3 contributor. Refactored duplicated Terraform/OpenTofu configurations into parameterized `.tfvars` templates and added AWS Pay-As-You-Go deployment support while keeping complex Salt highstates stable.
* **Pipeline Orchestration:** Built modular **n8n** workflows to coordinate 6 non-linear build validation pipelines across 70+ minion configurations, automating Slack reporting and re-triggers.
* **Internal Observability:** Created a containerized **Python** web dashboard (deployed via GitLab CI and monitored with SUSE Multi-Linux Manager) to aggregate test results across pipelines and reconcile them directly against GitHub issue boards.
* **Release Speed:** Parallelized **Jenkins as Code** pipelines to cut release validation from 5 days down to 18 hours, supporting 24-hour CVE-to-release turnarounds.
* **AI Tooling:** Built and maintain shared **Claude** skill plugins to standardize routine automation and debugging tasks for my team.

#### Core Stack
* **IaC & Config:** OpenTofu / Terraform, Salt, Ansible
* **CI/CD & Orchestration:** Jenkins (Jenkins as Code), GitLab CI, GitHub Actions, n8n
* **Cloud & Containers:** Kubernetes, Docker / Podman, AWS, Azure, Enterprise Linux
* **Languages & Monitoring:** Python, Groovy, Ruby, SQL, Grafana, Prometheus

---
[LinkedIn](https://www.linkedin.com/) · maximenoel18@gmail.com
