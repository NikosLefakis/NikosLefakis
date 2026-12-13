<!-- Animated header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=200&section=header&text=Nikos%20Lefakis&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Software%20engineer%20%C2%B7%20Full%20stack%20developer%20%C2%B7%20Heraklion%2C%20Crete&descAlignY=57&descSize=17" width="100%" alt="Nikos Lefakis, software engineer and full stack developer in Heraklion, Crete" />

<div align="center">

<a href="https://nikoslefakis.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=900&color=7AA2F7&center=true&vCenter=true&width=680&lines=I+build+web+products+end+to+end;TypeScript+%C2%B7+Next.js+%C2%B7+Node+%C2%B7+Python+%C2%B7+PostgreSQL;Building+Apodix%3A+verification+for+AI+coding+agents;Open+to+freelance+and+full-time+work" alt="I build web products end to end. TypeScript, Next.js, Node, Python, PostgreSQL. Building Apodix. Open to freelance and full-time work." />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-nikoslefakis.vercel.app-7AA2F7?style=for-the-badge&logo=vercel&logoColor=white)](https://nikoslefakis.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-nikoslefakis-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nikoslefakis/)
[![X](https://img.shields.io/badge/X-@N1ckosL90510-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/N1ckosL90510)
<img src="https://komarev.com/ghpvc/?username=NikosLefakis&style=for-the-badge&color=bb9af7&label=Profile+views" alt="Profile views" />

</div>

## 👋 About me

```ts
const nikos = {
  based: "Heraklion, Crete 🇬🇷",
  studies: "Computer Science, University of Crete",
  role: "Software engineer & full stack developer",
  builds: ["SaaS products", "AI apps (RAG, LLMs)", "business tools (CRMs)", "dev tools"],
  now: "Apodix: making sure AI agents' tests actually catch breaks",
  openTo: ["freelance projects", "full-time roles"],
};
```

## 🛠️ Tech stack

<table align="center">
  <tr><td><b>Frontend</b></td><td><img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,vite&perline=5" alt="TypeScript, React, Next.js, Tailwind CSS, Vite" /></td></tr>
  <tr><td><b>Backend</b></td><td><img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,python,fastapi&perline=5" alt="Node.js, NestJS, Express, Python, FastAPI" /></td></tr>
  <tr><td><b>Data</b></td><td><img src="https://skillicons.dev/icons?i=postgres,prisma,supabase,mysql&perline=5" alt="PostgreSQL, Prisma, Supabase, MySQL" /></td></tr>
  <tr><td><b>Ship & test</b></td><td><img src="https://skillicons.dev/icons?i=vercel,docker,vitest,git,github&perline=5" alt="Vercel, Docker, Vitest, Git, GitHub" /></td></tr>
  <tr><td><b>Also</b></td><td><img src="https://skillicons.dev/icons?i=java,c,cpp&perline=5" alt="Java, C, C++" /></td></tr>
</table>

## 🚀 Selected work

| Project | What it does | Built with | Links |
|:--|:--|:--|:--|
| **Apodix** <br/> [![MIT](https://img.shields.io/github/license/NikosLefakis/apodix?style=flat-square&color=7AA2F7)](https://github.com/NikosLefakis/apodix/blob/main/LICENSE) | Open-source verification for AI coding agents: checks that the tests behind each acceptance criterion would actually catch a break. | Python · pytest · mutation testing | [Code](https://github.com/NikosLefakis/apodix) · [Site](https://nikoslefakis.github.io/apodix/) |
| **FormaRep** | Fitness SaaS: workouts, cardio and nutrition logging, with an AI coach and meal planner on a Pro plan. | Next.js · Prisma · Clerk · Stripe · Gemini | [Live](https://formarep.site) |
| **Docveo** | Upload a PDF and chat with it. RAG with vector search on Supabase pgvector. | Next.js · Supabase · Groq · Gemini | [Live](https://docveo-beige.vercel.app) |
| **GLOSSA Online** | Browser IDE for the Greek pseudocode of the national exams, with its own lexer, parser and interpreter. | React · Monaco · FastAPI | [Code](https://github.com/NikosLefakis/pseudocode-gr) · [Live](https://pseudocode-gr.vercel.app) |
| **SmartWaves** | Website of a web design and development studio in Heraklion. | Next.js · Framer Motion | [Live](https://smartwaves.gr) |

<details>
<summary><b>🔍 How Apodix works</b></summary>
<br/>

```mermaid
flowchart LR
    A[Acceptance criterion] --> B[Find the Python code it depends on]
    B --> C[Break that code on purpose]
    C --> D[Run the pytest suite]
    D -->|a test fails| E[✅ Criterion is protected]
    D -->|all tests pass| F[⚠️ Gap: no test guards it]
```

</details>

<details>
<summary><b>💼 Client and business tools</b></summary>
<br/>

- **Travel agency CRM**: on-premise CRM running over the office LAN. React (Vite), Node/Express, PostgreSQL.
- **Suppliers CRM**: internal CRM with contacts, companies, reminders and email templates. NestJS + Next.js monorepo, Prisma, PostgreSQL.

</details>

<details>
<summary><b>📂 More projects</b></summary>
<br/>

- **[Portfolio](https://github.com/NikosLefakis/nikoslefakis_portfolio)**: personal site and interactive resume. Next.js, Tailwind CSS, Framer Motion.
- **[LensHub](https://github.com/NikosLefakis/LensHub)**: marketplace for photographers to sell, rent and swap gear, and to report stolen equipment. React, PHP, MySQL, Docker.
- **[e-library](https://github.com/NikosLefakis/e-library)**: REST API for an e-library with auth, borrowing and reviews. Express, Sequelize, SQLite.

</details>

<details>
<summary><b>🧠 Computer science foundations</b></summary>
<br/>

University coursework, beyond the web:

- **UNIX shell** in C with pipes and redirection, and **thread synchronization** with POSIX threads and semaphores.
- **Command-line antivirus** in C: directory monitoring, YARA rule scanning and ransomware detection.
- **Domain-specific language** in C++ for simulating Pokémon battles.
- **Maze game on FPGA** in SystemVerilog with VGA output.
- **Vehicle rental system** in Java (Jakarta EE, MySQL), and **graph analysis** of streaming-platform data in Python.

</details>

## 🐍 Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NikosLefakis/NikosLefakis/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NikosLefakis/NikosLefakis/output/github-snake.svg" />
  <img alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/NikosLefakis/NikosLefakis/output/github-snake.svg" width="100%" />
</picture>

<div align="center">

**Have a project in mind?** Message me on [LinkedIn](https://www.linkedin.com/in/nikoslefakis/) or reach me through my [portfolio](https://nikoslefakis.vercel.app).

</div>

<!-- Animated footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer&animation=twinkling" width="100%" alt="" />
