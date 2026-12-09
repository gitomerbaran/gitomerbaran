# Ömer Berkay Baran

**Software Engineer | Mobile, Backend & Applied AI**

I build mobile applications with Flutter, develop backend services in Go, and work on AI features for search, language, and speech. I graduated in Software Engineering from Fırat University and am pursuing a thesis-based M.Sc. in Artificial Intelligence Engineering at Malatya Turgut Özal University.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/gitomerbaran)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/omerberkaybaran/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:omerberkaybaran@gmail.com)

## Architecture & technology choices

I start with the product requirements and the constraints the team will have to live with. For a service, I compare candidates by runtime behavior under load, ecosystem maturity, deployment and debugging costs, and how easily the team can maintain them. I use documentation, small prototypes, and targeted benchmarks to check assumptions before committing to a stack.

- **Application structure.** Modular service boundaries, explicit dependencies, and shared packages where they simplify development across mobile, web, and backend. 
- **Data and communication.** PostgreSQL for relational data, Redis where caching or short-lived state has a clear purpose, and WebSockets or WebRTC where the interaction requires real-time communication.
- **Backend runtimes.** Go is my current backend focus. I’m also exploring C# and ASP.NET Core for API development, and Rust for systems programming, ownership, and memory safety.

## Languages & tools

![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Go](https://img.shields.io/badge/Go-007D9C?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-CE422B?style=flat-square&logo=rust&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)

| Area | Technologies |
| --- | --- |
| Mobile | Flutter, Dart, Riverpod, BLoC, React Native, Expo |
| Web | React, Next.js, JavaScript |
| Backend | Go, ASP.NET Core (.NET), Rust, Auth0, JWT |
| Data & real-time | PostgreSQL, Redis, Firebase, WebSockets, WebRTC, LiveKit |
| AI & ML | Python, LangChain, PyTorch, scikit-learn, embeddings, vector search |
| Delivery & tooling | Git, GitHub, Docker, Docker Compose, pnpm, Turborepo |
| Game development | Unity, C#, gameplay systems, simulation prototyping |

## Testing, CI/CD & performance

| Area | Engineering practices |
| --- | --- |
| Testing | Unit tests for core behavior, integration tests for APIs and persistence, and regression checks for failure cases |
| CI/CD | Reproducible builds, automated tests, dependency checks, and deployment checks |
| Performance | Baseline measurements, API latency and throughput, SQL query plans, indexing, caching, and load testing |
| Memory & concurrency | Profiling heap usage and allocations, looking for objects retained longer than needed, bounding concurrent work, and studying Go and .NET garbage collection alongside Rust ownership |
| Reliability & security | Timeouts, cancellation, safe retries, dependency checks with govulncheck, and secret scanning with Gitleaks |

## AI integration

- **LLMs & retrieval.** At the International Labour Association (ILA), I worked on LangChain-based RAG, including document preparation, chunking, embeddings, and vector retrieval. My remote project work with ILA also covered text toxicity detection and translation.
- **Agent workflows.** I’m exploring tool calling, structured outputs, and how to evaluate whether an agent completes a task reliably. I look at tool errors, latency, and when a workflow should return control to the user.
- **Machine learning & deep learning.** I build baselines with scikit-learn and train models with PyTorch. I use held-out data and error analysis to compare results.
- **Speech & language.** I’ve worked with speech recognition, voice activity detection, machine translation, and speech synthesis. When integrating these components, I pay attention to response delay and how errors propagate from one stage to the next.
