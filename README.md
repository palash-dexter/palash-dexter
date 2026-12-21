<div align="center">

<img src="./assets/header.svg" width="100%" alt="Palash Dewangan, Backend Software Engineer" />

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-6DB33F?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-rose-two-fr7fa3xj8l.vercel.app/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFB454?style=for-the-badge&logo=leetcode&logoColor=0f1a17)](https://leetcode.com/palash_dexxter/)
[![GitHub](https://img.shields.io/badge/GitHub-0f1a17?style=for-the-badge&logo=github&logoColor=white)](https://github.com/palash-dexter)

<!-- Add your real links, then move these above this comment:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR-LINKEDIN)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL)
-->

</div>

## `GET /about`

```json
{
  "name": "Palash Dewangan",
  "role": "Backend Software Engineer",
  "location": "Hyderabad, India",
  "focus": [
    "Scalable Java and Spring Boot microservices",
    "Secure REST APIs, JWT auth, relational DB optimization",
    "Blockchain verification and financial anomaly detection",
    "Data structures, algorithms and system design"
  ],
  "motto": "Build with precision. Solve with logic. Scale with confidence."
}
```

## `GET /architecture`

How a request travels through the APIs I like to build:

```mermaid
flowchart LR
    A([Client]) -->|HTTPS| B{JWT filter}
    B -->|invalid| X([401 Unauthorized])
    B -->|valid| C[Controller]
    C --> D[Service]
    D --> E[Repository]
    E --> F[(MySQL / PostgreSQL)]
```

## `GET /projects`

### 💊 Medicine Tracker Blockchain
**Fighting counterfeit medicines** with tamper-evident supply chain records and real-time authenticity checks.

[Live app](https://medicine-tracker-blockchain-frontend.vercel.app/) · [Code](https://github.com/palash-dexter)

### 📊 Financial Anomaly Detection
**Spotting suspicious transactions** by detecting irregular patterns in financial datasets.

[Code](https://github.com/palash-dexter)

### 🌐 Developer Portfolio
**My work in one place**, built with Next.js and TypeScript.

[Live site](https://portfolio-rose-two-fr7fa3xj8l.vercel.app/)

## `GET /stack`

| Layer | Tools |
| :-- | :-- |
| Backend | ![](https://skillicons.dev/icons?i=java,spring,maven) |
| Data and DevOps | ![](https://skillicons.dev/icons?i=mysql,postgres,docker,git,github) |
| Frontend and IDE | ![](https://skillicons.dev/icons?i=react,nextjs,ts,idea) |

## `GET /metrics`

<div align="center">

<img src="https://streak-stats.demolab.com?user=palash-dexter&hide_border=true&background=0f1a17&ring=6DB33F&fire=FFB454&currStreakLabel=FFB454&sideLabels=f2f7f4&currStreakNum=f2f7f4&sideNums=f2f7f4&dates=8b9a94" width="70%" alt="GitHub streak" />

<img src="https://leetcard.jacoblin.cool/palash_dexxter?theme=dark&ext=heatmap&border=0" width="70%" alt="LeetCode stats" />

</div>

---

<div align="center">

`HTTP 200 OK` — thanks for calling. Open to a conversation about backend systems.

</div>
