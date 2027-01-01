# Saumya Shrivastava - Portfolio Website

Personal portfolio website showcasing both my software-engineering experience and my ML / applied AI projects and research, supporting MS applications in Software Engineering with AI/ML specialization and in AI/ML.

🔗 **Live Site:** [https://smy14r.github.io/](https://smy14r.github.io/)

## About Me

Software Development Engineer 2 at Adobe with 4.5+ years of experience. My work spans production services, backend APIs and release engineering, alongside ML experiments, retrieval, LLM evaluation and multi-agent tooling. My research interests include trustworthy AI, robustness, calibration and optimization.

## Features

- **Responsive Design:** Mobile-friendly layout that works on all devices
- **Consistent Cards:** Shared padding, corners, heading typography and icon sizes; equal-height project and personal cards in multi-column grids, with content-sized featured cards and mobile stacks
- **Interactive Navigation:** Smooth scrolling sidebar and mobile navigation
- **Two Visible Tracks:** Software Engineering and ML & Applied AI, with direct navigation and hero links; neither track is hidden behind a toggle
- **Work Showcase:** Production-engineering highlights, two independent software projects, and four ML / applied AI projects; descriptions and evidence stay together, with compact links and bottom-aligned technology tags
- **Publications Section:** Compact, equal-height desktop cards with smaller metadata and aligned paper/code links; every card retains its description, with content-sized mobile stacks
- **Skills Overview:** Visual representation of technical skills and expertise
- **Beyond Engineering:** Languages and International Experience cards above a full-width Chess Achievements panel with a chess piece, tournament participation, national rank and championship achievements; centered layout capped at 900px with responsive stacking, scroll reveal and reduced-motion support
- **Contact Information:** Easy ways to get in touch

## Technical Stack

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Framework:** Custom CSS with responsive design patterns
- **Icons:** Font Awesome 4.7.0
- **Fonts:** Google Fonts (Montserrat)
- **Hosting:** GitHub Pages

## Projects Featured

### Software Engineering
- **Adobe — Installer Signing & Notarization** — Asynchronous signing with scalable API/worker tiers, durable state, resumable workflows and content-based deduplication. Stack: Java, Spring Boot, RabbitMQ, PostgreSQL, Amazon S3. *Adobe Internal Code*
- **Adobe — Build & Installer Delivery** — Contributions to modular Python build and installer pipelines for Windows/macOS, with REST/Kafka lifecycle tracking and notifications. Stack: Python, Jenkins, Docker, Git, Artifactory, REST APIs, Kafka, Pytest. *Adobe Internal Code*
- [Java Impact Analyzer](https://github.com/smy14r/java-impact-analyzer) — Java change-impact CLI with explainable dependency paths, committed-revision comparisons, mapped test recommendations and cached AST reuse with full/incremental equivalence checks. Validated on Apache Commons CLI: 23 Java files and 884 reference edges. [Validation](https://github.com/smy14r/java-impact-analyzer#validation-and-results). Stack: Java, JavaParser, Maven, Git.
- [Reliable Workflow Execution Engine](https://github.com/smy14r/reliable-workflow-execution-engine) — Durable PostgreSQL-backed DAG scheduling with concurrent workers, isolated child-JVM execution, leases, bounded retries, crash recovery and hard timeouts validated through failure-injection tests. Local synthetic benchmarks measured 2.52x throughput from 1 to 4 workers and crash recovery in 9.046 s. [Results](https://github.com/smy14r/reliable-workflow-execution-engine#measured-local-results). Stack: Java, Spring Boot, PostgreSQL, Docker, Testcontainers.

### ML & Applied AI
- [cifar10-robustness-and-calibration](https://github.com/smy14r/cifar10-robustness-and-calibration) — Corruption robustness, adversarial attacks and calibration
- [lora-tool-calling-lab](https://github.com/smy14r/lora-tool-calling-lab) — Tool execution and no-call behavior; documented negative result
- [rag-hallucination-bench](https://github.com/smy14r/rag-hallucination-bench) — Exploratory evidence-aware detection
- [PassageWeave](https://github.com/smy14r/PassageWeave) — Local hybrid RAG with claim-level citations and abstention

### Research Interests
Trustworthy AI · LLM evaluation · Tool-using agents · Information retrieval · Robustness & calibration · Optimization

## Structure

```
.
├── index.html          # Main portfolio page
├── calender.html       # Dynamic calendar project
├── clock.html          # Digital clock project
├── style.css           # Custom styles
├── calender.jpg        # Calendar project screenshot
├── jsclock.jpg         # Clock project screenshot
├── tree.jpeg           # Background image
└── README.md           # This file
```

## Key Sections

1. **Home:** Actual professional title and a balanced Software Engineering + ML / Applied AI introduction, with direct links to both tracks
2. **Education:** Computer science degree, exchange semester and winter school
3. **About:** Software foundations and ML / applied AI research interests
4. **Experience:** Two concise Software and two Applied AI summaries with similar visual weight; supporting architecture and delivery highlights appear in Software Engineering
5. **Software Engineering:** Two concise Adobe work highlights, marked *Adobe Internal Code*, plus Java Impact Analyzer and Reliable Workflow Execution Engine with GitHub links; RelengDesk appears only under Research & Publications
6. **ML & Applied AI:** Four projects with unchanged results, limitations and evidence links; the existing `#projects` anchor remains valid
7. **Research & Publications:** Academic work in agents, optimization and release engineering; paper artifacts remain here
8. **Contact:** Contact information and social links

## MS Application Positioning

Maintain one balanced portfolio rather than separate copies. Tailor the emphasis in application materials: software-first for Software Engineering with AI/ML specialization, and research/ML-first for AI/ML programs. The website preserves the same roles, dates and evidence for both audiences; software tenure is not presented as ML tenure.

For Software Engineering programs with an AI focus, the Adobe signing and notarization service demonstrates asynchronous architecture, concurrency and reliability in distributed systems. These are foundations relevant to production AI systems, but the service is presented as software engineering work, not an AI project.

The Adobe build and installer-delivery framework adds evidence of modular software architecture, event-driven systems and developer tooling, with contribution wording preserved rather than implying sole ownership.

## Connect With Me

- 📧 Email: saumya14r@gmail.com
- 💼 LinkedIn: [saumya14s](https://www.linkedin.com/in/saumya14s/)
- 🐙 GitHub: [smy14r](https://github.com/smy14r)
- 📝 Medium: [@saumya14s](https://medium.com/@saumya14s)
- **Kaggle:** [saumya14](https://www.kaggle.com/saumya14)
- 📍 Location: Noida, Uttar Pradesh, India

## Professional Highlights

- **Software Development Engineer 2 · 4.5+ years** at Adobe, working on applied AI
- **Adobe Experience:** Distributed installer signing and notarization, modular Python build pipelines and installer creation, AEM metadata APIs, multi-agent citation evaluation, knowledge-graph/RAG systems and approval-gated MCP operations, summarized within the existing experience card
- **Research Internship:** Seven weeks at National Chung Cheng University in trustworthy data governance, applying explainability and fairness toolkits and exploring adversarial robustness
- **Product Internship:** Spring Boot/Kibana offer-consumption analytics and centralized ELK logging at Adobe; led to a full-time offer
- **Published Researcher** - International Journal of Information Technology (IJIT), 2025
- **IRJET Publication** - [Capability Is Not Consistency: A Five-Repeat, Execution-Gated Study of Tool-Using Agents in Sessionless MCP Workflows](https://www.irjet.net/archives/V13/i12/IRJET-V13I1228.pdf) — Saumya Shrivastava; Volume 13, Issue 12, Dec 2026, S.No. 28 ([journal issue](https://www.irjet.net/volume13-issue12))
- **IJSRD Publication** - [Sharp Predecessor Bounds and Attainment Thresholds for Rounded Quadratic Gradient Descent](https://www.ijsrd.com/articles/IJSRDV14I100066.pdf) — Saumya Shrivastava; Volume 14, Issue 10, 2026, pp. 182–186 · [Code](https://github.com/smy14r/rounded-gradient-descent-research).
- **IJIT Co-author:** RelengDesk — with Satyendra Tiwari
- **CGPA:** 9.83/10 from Chitkara University
- **International Experience:** ERASMUS+ exchange in Croatia, Research intern in Taiwan
- **International Chess Player:** FIDE-rated
- **Languages:** Hindi (Native), English (B2), Japanese (A1)

## License

© 2025 Saumya Shrivastava. All rights reserved.

## Acknowledgments

- Design inspired by modern portfolio best practices
- Icons from Font Awesome
- Fonts from Google Fonts

