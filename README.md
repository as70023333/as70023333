# Welcome to My Security Engineering Portfolio

> **Focus**: # Civic Defense & Security Engineering
> **Learning**: ADHD/Dyslexia-friendly CCSP, AWS, Azure, SRE study guides below  

**I build free, open-source tools to fight for the other person.**  
My mission is to counter mass surveillance, algorithmic exploitation, and tech monopolies through **local-first AI** and **automated privacy controls**—equipping civic organizations, nonprofits, public schools, and the free press to defend their autonomy when they dont have the big enterprise budgets.  I believe that **Artificial Intelligence and foundational technology are the intellectual property of the public, not Big Tech.** If the public funds, uses, or is impacted by a system, the public must own, control, and be able to audit it. 

I believe emerging technologies, especially AI, must be built 'for the people.' Too often, the tech industry treats foundational innovations purely as vehicles for rapid monetization, ignoring the downstream societal ramifications. As a security professional, I advocate for human-centric design, ethical guardrails, and responsible stewardship of the technology we create. We build it, so we own the consequences.Technology must remain a transparent tool that serves the public mission, not a proprietary walled garden.

##  Engineering Principles

These principles guide every project, script, and framework I build or contribute to:

### 1.  Local-First Data Sovereignty & Low-Extraction
Sensitive data stays on hardware the user controls. Compute runs locally via loopback interfaces (`127.0.0.1`). 
> **The Stance:** Low usage telemetry is collected, and **no data should is ever siphoned off to train Big Tech’s proprietary AI models.** What belongs to the people stays with the people.

### 2.  Privacy Through Transparent Automation, Not Opaque AI
Under-resourced teams do not have time to tune complex security dashboards. Hardening, metadata stripping, tracker blocking, and encryption must work out of the box with zero ongoing maintenance.
> **The Stance:** When automation or AI is used, it must be deterministic and open-source. We reject proprietary "black box" AI that makes decisions on behalf of the public without their understanding or consent.

### 3.  Zero-Cost, Low-Resource Resilience
Civic organizations, public schools, and critical infrastructure run on tight budgets. Tools are built as lightweight, single-binary, or containerized deployments (Go, Python, Docker) that run on modest local servers.
> **The Stance:** We refuse to pay artificial "AI tolls" or subscription rents to monopolies. Public infrastructure and security should be built on public, zero-cost foundations. 

### 4.  Anti-Monopoly & Open Interoperability
No vendor lock-in, proprietary formats, or walled gardens. Every tool relies on open standards, exports cleanly to portable formats (JSON, Markdown, SQLite), and can be forked, audited, and self-hosted independently.
> **The Stance:** **AI and tech are the People’s IP.** Tools must be open so they can be independently audited by the communities that rely on them.

### 5.  Human-in-the-Loop Governance
Automation and AI assist human judgment rather than replacing it. High-impact actions require explicit human approval, deterministic policy guardrails, and tamper-evident audit logs. 
> **The Stance:** AI is a tool owned by the people, not an autonomous corporate overlord. **Humans and animals are necessary; AI is just a tool.** The machine serves the public; the public does not serve the machine. Boys with toys do not determine the course of humankind.

   
---

## Public Showcase Labs

Quick links to my primary open-source reference architectures:

* **[azure-paas-secure-baseline-bicep](https://github.com/as70023333/maritime-nmea-detector)**
  * **Focus:** Secure-by-default Azure Bicep modules for mission-critical PaaS (APIM, Cosmos DB, Key Vault) paired with an Azure DevOps pipeline that enforces security guardrails via PSRule before deployment.
  * **Key Tools:** Azure Bicep, Azure DevOps YAML, PSRule for Azure, Microsoft Sentinel diagnostics, and NIST 800-53/CIS control mapping.

* **[maritime-nmea-detector](https://github.com/as70023333/maritime-nmea-detector)**
  * **Focus:** Automated detection of GPS/AIS spoofing and data corruption in maritime OT networks.
  * **Key Tools:** Python NMEA 0183 checksum validation, log parsing, and legacy protocol security.

* **[visual-purdue-model-ot](https://github.com/as70023333/visual-purdue-model-ot)**
  * **Focus:** Making dense OT security concepts visual and accessible, emphasizing IEC 62443 L3/L4 network segmentation.
  * **Key Tools:** Native GitHub Mermaid.js diagrams, Markdown, and Python asset classification.

* **[security-automation-lab](https://github.com/as70023333/security-automation-lab#%EF%B8%8F-modern-security-automation-lab)**
  * **Focus:** Real-time threat detection, incident triage, and automated containment.
  * **Key Tools:** GitHub audit log detectors, Okta session revokers, and local media privacy scrubbers.
 
*  **[SRE Multi-Cloud Streaming Delivery & Resilience Platform](https://github.com/as70023333/multicloud-streaming-iac#multi-cloud-streaming-delivery--resilience-platform-multicloud-streaming-iac)**
  * **Focus:** AWS/GCP Multi-Cloud Footprint, Container Orchestration, CDN Observability, IaC & Serverless DBs
  * **Key Tools:** GMulti-Cloud (AWS + GCP):  AWS ECS, CloudFront, Aurora Serverless alongside GCP Cloud Functions.
                   IaC & Frameworks: Built with Terraform, Node.js, GraphQL, SQL, and PostgreSQL/MongoDB.
                   CDN Observability: Showcases caching, proxy routing, latency optimization, and monitoring.


Under Construction

*  **[devops-infrastructure-lab](./as70023333/devops-infrastructure-lab)**
  * **Focus:** Cloud Infrastructure-as-Code (IaC) and local-first AI setups.
  * **Key Tools:** Terraform blueprints, containerized local LLM proxies (Ollama/Llama) with PII stripping, and lightweight monitoring.

* **[devsecops-pipeline-lab](./as70023333/devsecops-pipeline-lab)**
  * **Focus:** Security automation inside modern CI/CD delivery pipelines.
  * **Key Tools:** GitHub Actions SAST gates (Semgrep), dependency checks, Checkov IaC linting, and OWASP ZAP scanners.

  * Sliding-scale technical workshops with **free access** for displaced tech workers and underrepresented developers.

---

##  Technical Toolkit

* **Languages:** Python, Bash, Go, SQL, YAML/JSON
* **Security & Automation:** Scapy, OpenCV, Semgrep, OWASP ZAP, Checkov, Splunk, Sigma
* **Cloud & DevOps:** Docker, GitHub Actions, Terraform, AWS, Okta/Entra ID, Ollama/Local LLMs

---

##  **Connect & Collaborate:** [Link to Portfolio / Substack / Contact]
## ♿ Accessibility Commitment 
## All study materials and documentation follow neurodivergent-friendly practices:
*  Chunked content — Sections under 300 words, clear headings
*  Plain language first — Technical terms defined on first use
*  Visual anchors — Tables, emojis, and lists instead of walls of text
*  Screen-reader compatible — Semantic Markdown, alt-text for images
*  Focus-friendly — Minimal distractions, logical progression
*  Movement reminders — Study loops include break prompts

