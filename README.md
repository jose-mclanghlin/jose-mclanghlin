<h1 align="center">Hi, I'm José Manuel Mc Langhlin 👋</h1>
<h3 align="center">DevOps Engineer · Software Architect · Cloud-Native &amp; .NET</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&center=true&vCenter=true&width=600&lines=Platform+Engineering+on+AWS+%26+Kubernetes;Infrastructure+as+Code+with+Terraform+%2B+Terragrunt;GitOps+%7C+DevSecOps+%7C+FinOps;Clean+Architecture+%7C+DDD+%7C+CQRS+in+.NET" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jose-mclanghlin/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/mclanghlin/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

---

## 🧭 What I do

I build **platforms that let teams ship safely and fast**: from well-architected .NET backends to the cloud infrastructure, pipelines and guardrails that run them in production.

- 🏗️ **Software Architecture**: Clean Architecture, DDD, CQRS and event-driven systems in **.NET / ASP.NET Core**
- ☁️ **Cloud & Platform Engineering**: multi-account **AWS** (EKS, ECS, RDS, S3, IAM, VPC) with **Terraform + Terragrunt**
- 🔁 **CI/CD & GitOps**: reusable pipelines, environment promotion and **Argo CD**-driven delivery
- 🔒 **DevSecOps**: shift-left security with **SonarQube** and **Trivy**, secret management with **Infisical** and **External Secrets**
- 💸 **FinOps**: cost visibility in IaC with **Infracost** and right-sizing of Kubernetes workloads
- 🤖 **Automation & AI**: workflow automation with **n8n** and AI-assisted engineering

## 🔭 Currently exploring

- ♻️ Platform re-engineering with everything managed as code
- 🧪 Standardized CI/QA pipelines for micro-frontend architectures
- ⬆️ Terragrunt 1.x and modern IaC workflows
- 📉 Cost-aware infrastructure (Infracost in pull requests)

---

## 📌 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### ⛵ [borneo](https://github.com/jose-mclanghlin/borneo)
A reusable **Helm chart library** for building modular, scalable Kubernetes deployments.

- One shared base chart that each app reuses through small values files
- **Values schema validation** and per-environment configuration
- Secrets handled through **External Secrets Operator** (AWS-ready)
- Base container images with built-in **OpenTelemetry** instrumentation

![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)

</td>
<td width="50%" valign="top">

### 🔁 [gitops](https://github.com/jose-mclanghlin/gitops)
A **GitOps delivery platform** for multi-environment Kubernetes using **Argo CD**.

- **Environment-as-code**: clear promotion path from dev to prod
- Apps deployed from the `borneo` chart library (single-source pattern)
- Cluster add-ons from upstream charts with values kept in Git (multi-source pattern)
- Declarative deployments with automated sync and drift reconciliation

![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitOps](https://img.shields.io/badge/GitOps-333?style=flat-square&logo=git&logoColor=white)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🏗️ [infra-tf](https://github.com/jose-mclanghlin/infra-tf)
Base template for **AWS infrastructure with Terraform + Terragrunt**: VPC, EC2/Auto Scaling, S3 and DynamoDB remote state, with a clean, DRY, multi-environment structure.

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Terragrunt](https://img.shields.io/badge/Terragrunt-5C4EE5?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

</td>
</tr>
</table>

> 💡 **borneo** defines *what* gets deployed (charts and values), **gitops** defines *where and when* (clusters, environments and sync policies), and **infra-tf** provisions the cloud underneath.

---

## ⚡ Tech Stack

**Backend & Architecture**

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-68217A?style=flat-square&logo=dotnet&logoColor=white)
![DDD](https://img.shields.io/badge/DDD-333?style=flat-square)
![CQRS](https://img.shields.io/badge/CQRS-333?style=flat-square)

**Cloud, IaC & Containers**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Terragrunt](https://img.shields.io/badge/Terragrunt-5C4EE5?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat-square&logo=istio&logoColor=white)

**CI/CD, Security & FinOps**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=flat-square&logo=sonarqube&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white)
![Infisical](https://img.shields.io/badge/Infisical-000000?style=flat-square)
![Harbor](https://img.shields.io/badge/Harbor-60B932?style=flat-square&logo=harbor&logoColor=white)
![Infracost](https://img.shields.io/badge/Infracost-DB44B8?style=flat-square)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

**Data & Messaging**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Cosmos DB](https://img.shields.io/badge/Cosmos_DB-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white)
![ELK](https://img.shields.io/badge/ELK-005571?style=flat-square&logo=elastic&logoColor=white)
![Kiali](https://img.shields.io/badge/Kiali-013144?style=flat-square)

---

## 🧠 Engineering principles

> **Everything as code** · **Secure by default** · **Observable from day one** · **Cost is a feature** · **Automate the boring, review the risky**

---

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=jose-mclanghlin&show_icons=true&theme=radical&hide_border=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=jose-mclanghlin&layout=compact&theme=radical&hide_border=true&langs_count=8" alt="Top languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=jose-mclanghlin&theme=radical&hide_border=true" alt="GitHub streak" />
</p>

---

<p align="center"><i>Bridging software architecture and cloud operations to deliver systems that are well-designed <b>and</b> production-ready.</i></p>
