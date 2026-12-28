# I modernize complex Java systems.

I'm Gustavo Azevedo, a senior full stack engineer in Brazil (UTC-3), working with Java, Spring Boot and Angular. I change systems that can't stop, one tested part at a time.

**[See the work with pictures](https://gustaazevedo.github.io)** · [LinkedIn](https://www.linkedin.com/in/gustavo-az-azevedo/) · *[Leia em português](README.pt-BR.md)*

## Projects you can run

My work as an employee is private, so these are independent projects. Each one starts on your computer with one command and Docker.

### [Na Régua](https://github.com/GustaAzevedo/na-regua): never two customers at the same time

<a href="https://github.com/GustaAzevedo/na-regua"><img src="https://raw.githubusercontent.com/GustaAzevedo/na-regua/main/docs/images/agenda.gif" width="720" alt="Weekly agenda of a barbershop. A booking is dragged over a taken time, which turns red, and then to a free one"></a>

Barbershop booking. A college project from 2022, rebuilt from the ground up.

- The database itself refuses two bookings at the same time, and a test sends many requests at once to prove it.
- Three separate domains. The build fails if one starts to depend on another.

`Java 17` `Spring Boot 4` `Spring Security` `PostgreSQL` `Angular 21` `Playwright`

### [MLConf](https://github.com/GustaAzevedo/MLConf-Back): one scan tells if the package belongs

<a href="https://github.com/GustaAzevedo/MLConf-Back"><img src="https://raw.githubusercontent.com/GustaAzevedo/MLConf-Back/main/images/check.gif" width="720" alt="Packages are scanned one after the other, and the screen turns red when one is not on the list"></a>

Built for a logistics provider that wanted to check packages faster, with an answer you can read from across the room. [API](https://github.com/GustaAzevedo/MLConf-Back) and [screens](https://github.com/GustaAzevedo/ml-conferencia).

- Scans wait in line and are sent one at a time, so none is lost or counted twice.
- Operators scan, managers finish. A test tries every private route without signing in.

`Java 17` `Spring Boot 4` `PostgreSQL` `Angular 21` `Signals` `Testcontainers`

### Multi-tenant stores (private code)

One codebase for many independent stores. Automated tests try to reach one store's data from another. If they get in, the build fails.

`TypeScript` `React` `Node.js` `PostgreSQL` `Terraform`

## How I work

- **I start with the rules.** What the business needs comes before any technology.
- **I change one part at a time.** Tests record how things work today, and people keep working.
- **AI helps, I decide.** Coding agents, RAG and MCP speed up analysis and code. The design and the result are my responsibility.

## Tools

| Area | |
|---|---|
| Back end | Java, Spring Boot, Spring Security, Hibernate/JPA, Node.js |
| Front end | Angular, TypeScript, RxJS, React |
| Data and messaging | PostgreSQL, Oracle, MongoDB, RabbitMQ |
| Delivery | Docker, Kubernetes, OpenShift, AWS, GitLab CI/CD, GitHub Actions, Terraform |

MBA in Software Engineering, FIAP. Technology degree in Internet Systems, Senac.
