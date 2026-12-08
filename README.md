# 👋 Hi, I'm Bhavesh Badhe

🧭 Product Management | Technical background in AI, Cybersecurity & Networking

I'm focused on **Product Management**, coming from a **B.Tech in Information Technology at Manipal University Jaipur**. I like finding the real problem behind a request, deciding what to build and what not to, and measuring whether it worked. Because I've built and tested systems myself (AI models, web portals, network security tools), I can work closely with engineers, understand trade-offs, and turn technical detail into clear product decisions.

📍 Jaipur, Rajasthan, India
🎓 Graduation Year: 2026

---

## 🧩 What I Bring

* 🔍 **Problem discovery** – Starting from users' needs: students, faculty, network admins
* 📝 **Specs & user stories** – Turning ideas into scoped requirements with clear goals and non-goals
* ⚖️ **Trade-off decisions** – Balancing accuracy, cost, privacy and speed (e.g. when an in-house model should hand off to a paid AI service)
* 📊 **Metrics that matter** – Defining success measures and evaluating them honestly, not just reporting the best-looking number
* 🤝 **Working with engineering** – Reading code, reviewing pull requests, and shipping safely with testing branches and automated checks
* 🛡️ **Security & privacy by design** – Spotting risks such as leaked credentials and data sharing before they reach users

---

## 🚀 Product Case Studies

### 🎓 [MUJ Project Allocation Portal](https://github.com/bhaveshbadhe/muj-project-allocation-portal)
**Problem:** Final-year project allocation at MUJ was manual and opaque. Students didn't know which projects had seats, and faculty fielded the same questions repeatedly.
**Users:** Students, faculty and admins.
**What we shipped:**
* Self-service portal where students pick projects with free seats, faculty manage their projects and admins oversee allocation (PHP, MySQL)
* **AI Project Assistant**, a chatbot that answers "who is my guide?", "which IoT projects are open?" or "mera project kya hai?" from live portal data
**Key product decisions:**
* **Build vs. buy:** a small in-house model handles common questions instantly and for free; only uncertain questions go to a paid LLM (Gemini or Claude), and that fallback is optional
* **Defined success up front:** answer most questions without the LLM while staying accurate. Result on unseen questions: **58% answered instantly at 96% precision**, and 82% routed to the right topic overall
* **Privacy:** the LLM sees only the asking user's own data, and the team is told exactly what leaves the server
* **Learning loop:** the model doesn't learn live from chat (risk of bad data); improvements come from reviewed real questions
* **Quality:** fixed crashing pages, removed hard-coded credentials, and added a testing branch with automated checks before anything reaches production

### 🌐 [AI SDN Dashboard](https://github.com/bhaveshbadhe/Ai-SDN-Dashboard)
**Problem:** Network admins need to see malicious traffic in a Software-Defined Network quickly.
**What I built:** An interactive dashboard (Python, Dash) that classifies packets with a Random Forest and shows alerts, top talkers and a network graph.
**Key product insight:** The model looked 99.98% accurate, but that came from memorising the test setup. With an honest evaluation it was 82.8%, and the data itself was mislabelled. I chose to **surface the problem in the product** with a data-quality warning rather than ship a misleading number.

### 🔬 [SDN Dataset – Phase 1](https://github.com/bhaveshbadhe/SDN-Dataset-Phase1)
Built the dataset behind the dashboard: Mininet topology plus capture scripts for normal and attack traffic (SYN flood, ARP spoofing).

### 📸 Face Recognition Attendance System
Automated classroom attendance using Python, OpenCV and MySQL.

---

## 🛠 Technical Toolkit

* **Languages:** Python, PHP, SQL, JavaScript, Bash
* **Data & AI:** scikit-learn, pandas, Plotly Dash, neural networks
* **Web:** PHP, MySQL, Bootstrap
* **Engineering workflow:** Git, GitHub pull requests, GitHub Actions
* **Security & Networking:** Burp Suite, Wireshark, Nmap, Metasploit, SDN (Mininet), Linux, VMware

---

## 📜 Certifications

* 🛡️ Junior Cybersecurity Analyst Career Path – Cisco Networking Academy (2025)
* ⚙️ JNCIA-DevOps (Associate) – Juniper Networks (2025)
* 🐍 Python Essentials 1 & 2 – Cisco Networking Academy (2025)
* ☁️ Google Cloud Study Jam – GDG MUJ (2024)

---

## 📫 Connect with Me

📧 **Email:** [badhebhavesh0706@gmail.com](mailto:badhebhavesh0706@gmail.com)
🔗 **GitHub:** [bhaveshbadhe](https://github.com/bhaveshbadhe)
💼 **LinkedIn:** [Bhavesh Badhe](https://www.linkedin.com/in/bhavesh-badhe)

---
