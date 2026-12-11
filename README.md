<div align="center">

<img src="assets/banner.svg" alt="Emanuel Chusgo - Backend Developer" width="100%" />

<br/>

<a href="https://emanuel-chusgo.netlify.app"><img src="https://img.shields.io/badge/🌐_Mi_Portfolio-00F5A0?style=for-the-badge&labelColor=161b22" /></a>
<a href="https://linkedin.com/in/emanuelchusgo"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=161b22" /></a>
<a href="https://github.com/Ema-42"><img src="https://img.shields.io/badge/GitHub-7B2FF7?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" /></a>

</div>

---

## 👋 Sobre mí

- 🎓 **Ingeniero de Sistemas** · Universidad San Francisco Xavier (USFX)
- 💻 Desarrollador **Backend** con experiencia **Full-Stack**
- 🧩 Me especializo en **microservicios** con NestJS, NATS y Redis
- 🐳 Despliego con **Docker**, Linux y pipelines **CI/CD**
- 🤖 Automatizo procesos con **n8n**, **OpenAI** y **RAG**
- 🧑‍🏫 Facilitador de cursos de **n8n + IA** y de **Git y GitHub**
- 📍 Sucre, Bolivia 🇧🇴

---

## 🛠️ Stack tecnológico

| | |
|:--|:--|
| **🧠 Lenguajes** | <img src="https://skillicons.dev/icons?i=ts,js,python,php,java,cs,bash,html,css" /> |
| **⚙️ Backend** | <img src="https://skillicons.dev/icons?i=nestjs,nodejs,express,prisma,fastapi,django,laravel" /> |
| **📡 Mensajería y caché** | <img src="https://skillicons.dev/icons?i=nats,redis" /> &nbsp; `Throttling` `Rate limiting` |
| **🗄️ Bases de datos** | <img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite,mongodb,redis,supabase" /> &nbsp; `pgvector` `Neon` |
| **🐳 DevOps** | <img src="https://skillicons.dev/icons?i=docker,gitlab,githubactions,linux,ubuntu,nginx,vercel,netlify" /> |
| **🎨 Frontend** | <img src="https://skillicons.dev/icons?i=nextjs,react,vue,angular,tailwind,bootstrap" /> |
| **🤖 IA y automatización** | <img src="https://skillicons.dev/icons?i=n8n,openai" /> &nbsp; `RAG` `Agentes de IA` `MCP` `WhatsApp Cloud API` |
| **🧰 Herramientas** | <img src="https://skillicons.dev/icons?i=git,github,gitlab,postman,jira,trello,powerbi" /> |
| **📋 Metodologías** | `Scrum` `Git Flow` `Code Review` `Clean Code` `Testing` |

---

## 🏗️ Arquitectura que manejo

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#00F5A0','lineColor':'#00D9F5','primaryTextColor':'#ffffff'}}}%%
flowchart LR
    C(["👤 Cliente<br/>Web · App · WhatsApp"]) --> N["🌐 Nginx"]
    N --> G["🚪 API Gateway<br/>NestJS + Throttler"]
    G <-->|"⚡ caché"| R[("Redis")]
    G == "NATS" ==> M1["🧩 Microservicio A"]
    G == "NATS" ==> M2["🧩 Microservicio B"]
    G == "NATS" ==> M3["🧩 Microservicio C"]
    M1 --> P1[("PostgreSQL")]
    M2 --> P2[("PostgreSQL")]
    M3 --> P3[("PostgreSQL<br/>+ pgvector")]
    style C fill:#7B2FF7,stroke:#fff,color:#fff
    style G fill:#00D9F5,stroke:#fff,color:#000
    style R fill:#DC382D,stroke:#fff,color:#fff
```

---

## 🚀 Qué hago

| | | |
|:--|:--|:--|
| **🔗 Microservicios** | NestJS + NATS, caché con Redis y throttling | Alta carga y alta disponibilidad |
| **🗄️ APIs y datos** | REST con Prisma + PostgreSQL | Transacciones, concurrencia y pgvector |
| **🐳 DevOps** | Docker, Linux, Nginx, PM2 | CI/CD en GitLab y GitHub Actions |
| **🤖 IA** | n8n, OpenAI, RAG, agentes | Chatbots de WhatsApp con memoria en Redis |

---

## 🎓 Formación

| Título | Institución | Año |
|:--|:--|:--:|
| 🎓 **Ingeniero de Sistemas** | Universidad San Francisco Xavier (USFX) | 2024 |
| 🏫 **Diplomado en Docencia para la Educación Superior** | CEPI · USFX | 2026 |
| 🐳 **Diplomado en DevOps** | CEPI · USFX | 2025 |
| 📋 **Scrum Fundamentals Certified (SFC)** | SCRUMstudy | 2025 |

<details>
<summary><b>🏅 Ver certificaciones y cursos</b></summary>
<br/>

- **NestJS + Microservicios: Aplicaciones escalables y modulares** — DevTalles (2025)
- **N8N + MCP: Automatización y agentes de IA** — DevTalles (2025)
- **Machine Learning with Python** — ScholarHat (2025)
- **Git & GitHub: Master Version Control** — ScholarHat (2025)
- **Power BI for Beginners** — Simplilearn | Microsoft (2025)
- 🥉 **3er lugar · Huawei ICT Competition (Cloud)** — Huawei (2022)
- **3er Congreso Internacional de Seguridad Informática** — AGETIC (2021)

</details>

---

## 🧑‍🏫 Docencia

| Curso | Contenido | Año |
|:--|:--|:--:|
| 🤖 **Chatbots Inteligentes con n8n** | Agentes de IA, RAG, memoria con Redis, audio y WhatsApp Cloud API | 2026 |
| 🌿 **Git y GitHub** | Nivel básico a intermedio: ramas, colaboración y flujos de trabajo | 2026 |
| 🧑‍💻 **Auxiliar de Docencia** | Análisis de Sistemas · USFX | 2023 |

---

<div align="center">

*«Código limpio, sistemas que escalan.»* 🚀

</div>
