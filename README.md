# 🚀 Cyber Threat Analytics Platform with Incident Visualization System

## 📌 Project Overview
The **Cyber Threat Analytics Platform with Incident Visualization System** transforms raw enterprise cybersecurity incident telemetry into clean, interactive, decision-ready intelligence. Security teams record thousands of daily incidents across diverse systems, making it difficult to isolate dangerous attack pathways, measure whether defensive investments reduce breach rates, or quantify post-breach recovery costs from raw logs alone.

Built on a cleaned and validated dataset of **100,000 incidents across 53 attributes**, this project bridges the gap between raw logs and executive risk governance through **seven cohesive Power BI dashboards**. Together, these dashboards map the entire incident lifecycle—from initial perimeter exposure, threat-actor profiling, and control effectiveness to detection/response bottlenecks, vulnerability/supply-chain risk, and post-breach financial recovery.

---

## 🗂️ Project Files
```text
├── Team Member PPT/                   # Individual presentation decks created by team members
├── Team Members Report/               # Individual milestone reports submitted by team members
├── Cyber_Threat_Analytics_Platform_with_Incident_Visualization System.pbix    # Main Power BI Desktop workbook containing all 7 interactive dashboards
├── LICENSE                            # MIT License file governing repository usage
├── README.md                          # Project documentation, insights, and repository overview
├──Cyber_Threat_Analytics_Platform_with_Incident_Visualization System_TeamB_PPT.pptx           # Consolidated team presentation deck
└── Cyber_Threat_Analytics_Platform_with_Incident_Visualization System_TeamB_PPT.docx                   # Consolidated team project report
```

---

## 🚀 Key Features
* **Automated Data Hygiene & Feature Engineering:** End-to-end Power Query pipeline that removes duplicate records, trims text, validates numeric/categorical types, preserves genuine outliers via IQR reference tables, and generates three operational columns (`Incident_Time_Period`, `High_Impact_Incident`, and `Response_Time_Category`)
* **7 End-to-End Interactive Dashboards:**
  * **Dashboard 1 – Cyber Threat Severity Analysis:** Evaluates severity distribution across industries, attack vectors, and geography alongside response times and financial loss
  * **Dashboard 2 – Cyber Attack Trend Analysis:** Tracks longitudinal incident volume across kill-chain stages, days of the week, months, quarters, and years
  * **Dashboard 3 – Security Control and Defense Effectiveness:** Measures how password policies, phishing awareness, security maturity, and active tools (Firewall, EDR, MFA, IDS) impact credential theft and attack success
  * **Dashboard 4 – Threat Intelligence and Risk Exposure:** Profiles threat actors (Cyber Criminals, Nation-State, Insiders, Hacktivists, Script Kiddies), zero-day vs. known-flaw costs, data exfiltration, and attack complexity
  * **Dashboard 5 – Incident Response and Impact Analysis:** Benchmarks detection time (MTTD), response time (MTTR), and downtime across company sizes, time-of-day shifts, and entry points
  * **Dashboard 6 – Vulnerability, Compliance & Supply Chain Risk:** Models CVSS exploit severity against open vulnerabilities, compromised records across compliance frameworks (HIPAA, NIST, ISO27001, PCI-DSS), and vendor ecosystem third-party risk
  * **Dashboard 7 – Post-Breach Progression and Recovery Economics:** Traces post-intrusion drop-off (Privilege Escalation → Lateral Movement → Persistence), recovery cost jumps, root-cause decomposition, and 24-hour exposure cycles
* **Multi-Dimensional Cross-Filtering & Slicers:** Dynamic page-level filtering by country, company size, internet exposure, compliance framework, business hours, risk level, attack complexity, patch age, time period, and SOC team size
* **Actionable Security Governance Insights:** Translates visual findings into concrete operational recommendations—such as prioritizing Email/Web vector defenses, accelerating the 60.67-day average patch cycle, capping concurrent open vulnerabilities below critical CVSS thresholds, and strengthening night-shift SOC staffing

---

## 🛠️ Tools & Technologies
* **Microsoft Power BI Desktop:** Interactive dashboard design, KPI cards, custom visuals (ribbon, funnel, waterfall, treemap, dual-axis combo, bubble, scatter, and map charts), and cross-filtering
* **Power Query (M):** Data ingestion, profiling, deduplication, type enforcement, outlier assessment, and derived column creation
* **GitHub:** Distributed version control, milestone tracking, and collaborative file management across team members
* **LaTeX & Microsoft Office:** Technical documentation, report compilation, and stakeholder presentations

---

## 👥 Team Learnings & Outcomes

### 🔧 Technical Skills
* **Large-Scale Data Preparation & Modeling:** Profiled and cleaned a 100K-row enterprise dataset in Power Query, learning how to handle missing values without distorting averages with zeros and using IQR tables to retain genuine high-impact outliers
* **Feature Engineering & Metric Design:** Created operational bucketing columns (`Incident_Time_Period`, `High_Impact_Incident`, `Response_Time_Category`) and learned when to pair raw totals with per-incident averages and rates to prevent group-size bias
* **Advanced Visual Encoding & UI Consistency:** Selected specialized visuals (funnel charts for kill-chain drop-off, waterfall charts for recovery cost buildup, ribbon charts for compliance ranking) while maintaining a unified layout grid, color palette, and slicer architecture across all seven pages

### 💡 Soft Skills
* **Question-Driven Analytical Framing:** Learned to define clear business and security questions (Q1–Q14) before building charts so every visual drives an actionable defensive recommendation
* **Cross-Team Collaboration & Version Control:** Coordinated parallel dashboard development across four teammates using GitHub, peer reviews, and shared design standards
* **Executive Storytelling & Data Integrity:** Practiced documenting slicer states, clarifying binary (`0/1`) indicators and decimal rates, and interpreting incomplete end-of-period trend drops cautiously when presenting findings

---

## 📈 Future Enhancements
* **Real-Time Telemetry Integration:** Connect Power BI to live SIEM/EDR incident feeds via automated pipelines instead of static CSV imports
* **Predictive Risk & Cost Modeling:** Incorporate machine learning models to forecast incident volume, predict breach likelihood from maturity/patch metrics, and estimate recovery costs early in an intrusion
* **Dataset & Feature Expansion:** Integrate external threat-intelligence feeds, vulnerability scanner outputs, vendor assessment scores, and security tooling cost data
* **Enhanced UI & Drill-Through Interactivity:** Add incident-level drill-through pages, custom tooltips, bookmark navigation, formatted percentage/Yes-No labels, and upgraded map visuals
* **Cloud Deployment:** Publish the reporting suite to the Power BI Service with scheduled data refreshes and role-based access for enterprise stakeholders

---

## 🏁 Conclusion
Across four structured milestones under the **Infosys Springboard Virtual Internship 7.0**, this project successfully transformed a raw 100,500-row cybersecurity dataset into an end-to-end **Cyber Threat Analytics Platform**. By combining rigorous data preprocessing with seven interconnected Power BI dashboards, the platform uncovers critical operational insights—including that detection latency (107.06 min) far exceeds response time (40.90 min), Email and Web vectors drive the highest severe incident volumes, Nation-State actors inflict the steepest financial losses ($154K avg), and containing intrusions before lateral movement and persistence dramatically reduces recovery costs. The resulting system equips security leaders with an evidence-based foundation for prioritizing controls, optimizing SOC staffing, and governing third-party and vulnerability risks.

---

## 💬 Contributors
* **Pari Patel**
* **Abisha S**
* **Sai Sri Venkata Gopi Nukala**
* **Hara Prasad Sahu**

*Mentor: NithyaSree | Infosys Springboard Virtual Internship 7.0 (Batch 4)*  
**Year:** 2026

---

## 📌 Notes
* **Analytical Scope:** All metrics and trends reflect the prepared *Enterprise Cyber Kill Chain Dataset* (100,000 records). Associations observed in the visuals indicate empirical patterns within the dataset rather than standalone proof of causation
* **Data Interpretation:** Sharp declines visible in the final months of longitudinal trend charts (late 2025) reflect partial reporting periods rather than an actual drop in threat activity
* **Acknowledgement:** Developed as part of the **Infosys Springboard Virtual Internship 7.0** (May – July 2026)

---

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file in the repository for details.
