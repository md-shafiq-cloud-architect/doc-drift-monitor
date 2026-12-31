# 🛡️ Automated Security & Compliance Doc Drift Monitor

Automated 24/7 monitoring engine tracking **97 official security whitepapers & CIS benchmarks (Pillars 01–28), NIST frameworks, cloud best practices (AWS, Azure, GCP), DevSecOps/HashiCorp/GitHub Actions guides, and FinTech AML/Compliance documents** for real-time updates.

* **Engine:** Python + BeautifulSoup4 (HTML & PDF SHA-256 content drift detection)
* **Automation:** GitHub Actions (Runs every 6 hours + Manual Dispatch)
* **Alerting:** Automatically opens a GitHub Issue & triggers Email notification on document updates.
