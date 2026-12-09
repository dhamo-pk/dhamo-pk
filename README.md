### Dhamo

**AI Engineer · Cloud Platform Architect · Quality Engineering** · Copenhagen, Denmark

#### Profile

I design, build and operate AI-based products on secure and reliable cloud platforms. My background is in quality engineering and test automation. This background determines my approach: risks and failure scenarios are identified and addressed before a system goes into production.

#### Areas of expertise

**AI and LLM engineering**
- Development and operation of voice and chat agents in production
- Integration of several AI providers through a common interface, to avoid dependency on a single vendor
- Retrieval pipelines (RAG) that keep the knowledge base of AI applications current
- Data protection by design, including documented GDPR consent

**Cloud platform architecture (AWS)**
- Multi-account AWS organisations with separate accounts per product and environment
- Organisation-wide guardrails (SCPs) that cannot be bypassed by account administrators
- Serverless architecture as the default, to keep operating costs proportional to usage
- Infrastructure as code with Terraform

**Identity and access management (IAM)**
- Single sign-on for all users, with multi-factor authentication at every sign-in and time-limited sessions
- No long-lived access keys and no individual IAM users, enforced by policy
- Role-based access concept for owners, partners and employees
- Central management of root accounts and a documented emergency access procedure

**CI/CD and DevOps**
- Automated deployments with GitHub Actions and key-free cloud authentication (OIDC)
- Separate pipelines for development, staging and production
- Container builds, automated smoke tests after each deployment, security scans and nightly checks
- Planned and monitored CI budget

**Quality engineering and test automation (SDET)**
- Long-standing experience as SDET, test automation architect and test manager
- Test automation for web, mobile, API and enterprise systems with Playwright, Cypress, Selenium, Appium and Tosca
- Automated quality gates in every pipeline, fast test suites, automated accessibility and performance checks

**Developer productivity and AI-assisted development**
- Own AI agent environment with project registry, security policies, safeguards against risky commands, specialised review agents and reusable skills
- Command-line tools for project setup with the correct cloud access, health checks, cost monitoring and a weekly status report (failed builds, open reviews, expiring domains and certificates)

#### Working principles

- **Documented decisions.** Decisions and trade-offs are recorded in writing and remain traceable.
- **Least privilege before automation.** Access is restricted first; the secure path is then made the simplest one.
- **Completion means verified use.** Passing tests are an intermediate step. A task is complete when it works end to end in a real environment.
- **Root cause before correction.** Every incident is analysed, its cause documented and the lesson made reusable.

#### Technical skills

With today's AI tools, I can learn a new system or technology within one weekend. The list below shows what I have already worked with in practice.

- **AI:** Claude API · OpenAI · Groq · OpenRouter · LLM integration · voice agents · RAG · prompt engineering · agentic coding
- **Cloud and platform:** AWS (Organizations, IAM Identity Center, SCPs, Lambda, API Gateway, CloudFront, Aurora DSQL, DynamoDB, RDS, Cognito, SES, WAF) · Terraform · Docker · Cloudflare Workers · Vercel
- **CI/CD and DevOps:** GitHub Actions (OIDC) · Azure DevOps · Jenkins · infrastructure as code
- **Software development:** TypeScript · React · Next.js · React Native · Node.js · Hono · Java · Python · PostgreSQL · Stripe
- **Testing and quality:** Playwright · Vitest · Cypress · Selenium · Appium · Tosca · JMeter · API testing · accessibility testing
- **Certification:** ISTQB Foundation Level

#### Public projects

| Project | Description |
|---|---|
| [web-quality-gate](https://github.com/dhamo-pk/web-quality-gate) | Quality gate for websites: browser-based checks of layout and colour, with thresholds derived from real defects |
| [briefmark](https://github.com/dhamo-pk/briefmark) | Browser extension: saves bookmarks to the user's own Google Sheet, with optional AI summaries |
| [terminal-card-lab](https://github.com/dhamo-pk/terminal-card-lab) | Test environment for Stripe Terminal card readers (sandbox) |
| [arduino_esp32](https://github.com/dhamo-pk/arduino_esp32) | ESP32 as a Bluetooth LE device, tested end to end with Appium |
| [pmog](https://github.com/dhamo-pk/pmog) | Project management (Kanban, backlog, sprints) with Google Sheets as the data store |
| [xiaomi-tv-debloat](https://github.com/dhamo-pk/xiaomi-tv-debloat) | Reversible optimisation of an Android TV via ADB, including rollback scripts |

The majority of my work consists of non-public client and product projects. Architecture details are available on request.

#### Contact

[LinkedIn](https://www.linkedin.com/in/dhamotharanpk/)
