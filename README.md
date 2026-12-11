<div align="center">

<a href="https://github.com/ladailoc">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=1200&color=58A6FF&center=true&vCenter=true&multiline=true&repeat=true&width=720&height=95&lines=La+Dai+Loc+%E2%80%94+Java+Backend+%26+Full-Stack+Engineer;Modular+Monoliths+%C2%B7+Workflow+Engines+%C2%B7+Clean+Architecture" alt="Typing SVG" />
</a>

<p>
  <a href="mailto:ladailoc9a3@gmail.com">
    <img src="https://img.shields.io/badge/Email-ladailoc9a3%40gmail.com-161B22?style=flat-square&logo=gmail&logoColor=EA4335" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/la-dai-loc-2b6013313">
    <img src="https://img.shields.io/badge/LinkedIn-La%20Dai%20Loc-161B22?style=flat-square&logo=linkedin&logoColor=0A66C2" alt="LinkedIn" />
  </a>
  <a href="https://github.com/ladailoc?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-Repositories-161B22?style=flat-square&logo=github&logoColor=white" alt="Repositories" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=ladailoc&color=1f6feb&style=flat-square&label=Views" alt="Profile Views" />
</p>

</div>

---

### `Developer.java`

```java
public record Developer(
    String name,
    String education,
    String focus,
    List<String> stack,
    List<String> engineeringPractices
) {
    public static Developer ladailoc() {
        return new Developer(
            "La Đại Lộc",
            "B.Eng. Software Engineering — Quy Nhon University",
            "Java Backend & Full-Stack Systems",
            List.of("Java 21", "Spring Boot", "PostgreSQL", "Flyway", "Next.js", "TypeScript", "Python"),
            List.of("Modular Monolith", "ArchUnit Boundaries", "Testcontainers", "Durable Outbox", "C++ DSA")
        );
    }
}
```

---

### Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,postgres,mysql,redis,mongodb,docker,git,ts,nextjs,react,tailwind,nodejs,express,python,fastapi,cpp,cs,dotnet,postman&perline=10" alt="Tech Stack" />
</div>

---

### Selected Projects & Code Highlights

| Repository | Stack | Engineering Highlights | Live Repo Stats |
| :--- | :--- | :--- | :--- |
| [**`workflow_builder`**](https://github.com/ladailoc/workflow_builder)<br><sub>[Architecture](https://github.com/ladailoc/workflow_builder/blob/master/docs/architecture.md) · [Tests](https://github.com/ladailoc/workflow_builder/tree/master/backend/src/test/java/com/fpt/workflow) · [Migrations](https://github.com/ladailoc/workflow_builder/tree/master/backend/src/main/resources/db/migration)</sub> | `Java 21` `Spring Boot 3.5` `PostgreSQL 17` `Flyway` `Next.js 16` `React Flow` `TanStack Query` | 12-package **modular monolith** enforced by **ArchUnit** (744 Java & 114 TS files); token-driven DAG engine, parallel/join, SLA, rework, durable outbox/jobs, SSRF connector guard, **Testcontainers** & **Vitest**. | ![Top Lang](https://img.shields.io/github/languages/top/ladailoc/workflow_builder?style=flat-square&color=b07219)<br>![Last Commit](https://img.shields.io/github/last-commit/ladailoc/workflow_builder?style=flat-square&color=1f6feb)<br>![Repo Size](https://img.shields.io/github/repo-size/ladailoc/workflow_builder?style=flat-square&color=2da44e) |
| [**`KLTN`**](https://github.com/ladailoc/KLTN)<br><sub>Graduation Thesis (`Driver Behavior Hybrid`)</sub> | `Python` `FastAPI` `YOLOv11m` `MediaPipe` `PyTorchVideo` `SQLAlchemy` `React 19` `Recharts` | Edge-cloud real-time driver behavior monitoring pipeline combining computer vision inference with a live telemetry dashboard. | ![Top Lang](https://img.shields.io/github/languages/top/ladailoc/KLTN?style=flat-square&color=3572A5)<br>![Last Commit](https://img.shields.io/github/last-commit/ladailoc/KLTN?style=flat-square&color=1f6feb)<br>![Repo Size](https://img.shields.io/github/repo-size/ladailoc/KLTN?style=flat-square&color=2da44e) |
| [**`opsflow`**](https://github.com/ladailoc/opsflow)<br><sub>[Project Docs](https://github.com/ladailoc/opsflow/tree/dev/docs)</sub> | `Java 21` `Spring Boot 4.1` `Flyway` `Next.js` `TypeScript` `Tailwind CSS` | Internal IT support ticketing & progress tracking platform delivered via structured WBS, QA specs, and PR feature workflow. | ![Top Lang](https://img.shields.io/github/languages/top/ladailoc/opsflow?style=flat-square&color=3178c6)<br>![Last Commit](https://img.shields.io/github/last-commit/ladailoc/opsflow?style=flat-square&color=1f6feb)<br>![Repo Size](https://img.shields.io/github/repo-size/ladailoc/opsflow?style=flat-square&color=2da44e) |
| [**`digital-library-system`**](https://github.com/ladailoc/digital-library-system) | `Java 17` `Spring Boot` `Spring Security 6` `MySQL 8` `Thymeleaf` `H2` | Role-based access control (`ADMIN`, `LIBRARIAN`, `MEMBER`), catalog search, stateful borrowing workflow, and integration tests. | ![Top Lang](https://img.shields.io/github/languages/top/ladailoc/digital-library-system?style=flat-square&color=b07219)<br>![Last Commit](https://img.shields.io/github/last-commit/ladailoc/digital-library-system?style=flat-square&color=1f6feb)<br>![Repo Size](https://img.shields.io/github/repo-size/ladailoc/digital-library-system?style=flat-square&color=2da44e) |
| [**`personal-calendar-system`**](https://github.com/ladailoc/personal-calendar-system-be) ([FE](https://github.com/ladailoc/personal-calendar-system-fe))<br>[**`spotify-fullstack`**](https://github.com/ladailoc/spotify-be) ([FE](https://github.com/ladailoc/spotify-fe)) | `TypeScript` `React` `Node.js` `Express` `MongoDB` `Socket.IO` | OAuth 2.0 (Google/Facebook), JWT auth, rate limiting, Cloudinary storage, real-time Socket.IO events, Zustand & shadcn/ui. | ![Stars](https://img.shields.io/github/stars/ladailoc/spotify-be?style=flat-square&color=e3b341)<br>![Last Commit](https://img.shields.io/github/last-commit/ladailoc/personal-calendar-system-be?style=flat-square&color=1f6feb) |
| [**`Edible_Bird-s_Nest_Shop`**](https://github.com/ladailoc/Edible_Bird-s_Nest_Shop_BE) ([FE](https://github.com/ladailoc/Edible_Bird-s_Nest_Shop_FE)) | `C#` `.NET Core` `Docker Compose` `JWT` `React` `Redux Toolkit` | Containerized e-commerce backend with EF migrations, JWT auth, and Ant Design / Material UI storefront. | ![Top Lang](https://img.shields.io/github/languages/top/ladailoc/Edible_Bird-s_Nest_Shop_BE?style=flat-square&color=178600)<br>![Stars](https://img.shields.io/github/stars/ladailoc/Edible_Bird-s_Nest_Shop_BE?style=flat-square&color=e3b341) |
| [**`CSES_Solutions`**](https://github.com/ladailoc/CSES_Solutions) · [**`olympic-training`**](https://github.com/ladailoc/olympic-training) · [**`SOLID`**](https://github.com/ladailoc/student_management_solid) | `C++` `Java` | **159+ C++ algorithmic solutions** (`71` CSES + `88` Olympic training covering DP, Graphs, Trees, Sorting & Searching) + Java OOP/SOLID. | ![Top Lang](https://img.shields.io/github/languages/top/ladailoc/CSES_Solutions?style=flat-square&color=f34b7d)<br>![Stars](https://img.shields.io/github/stars/ladailoc/CSES_Solutions?style=flat-square&color=e3b341) |

---

### GitHub Analytics

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=ladailoc&theme=github_dark" alt="GitHub Profile Summary" width="100%" />

<br/><br/>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="https://github-readme-stats-fast.vercel.app/api?username=ladailoc&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true" alt="GitHub Stats" width="100%" />
    </td>
    <td width="50%" align="center">
      <img src="https://streak-stats.demolab.com?user=ladailoc&theme=github-dark-blue&hide_border=true" alt="GitHub Streak" width="100%" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=ladailoc&theme=github_dark" alt="Most Commit Language" width="100%" />
    </td>
    <td width="50%" align="center">
      <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=ladailoc&theme=github_dark" alt="Repos per Language" width="100%" />
    </td>
  </tr>
</table>

</div>
