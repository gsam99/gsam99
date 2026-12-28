<a href="https://gsam99.github.io"><img src="assets/hero.svg" width="100%" alt="Samhita Gadamsetty, backend engineer, AI systems" /></a>

I build backend systems and put language models inside them: APIs, event pipelines, and the caching and guardrails that make AI features practical to run. I'm a Graduate Research Assistant at RIT, where I'm completing an MS in Computer Science (December 2026). Before that I spent three years as a software engineer at Accenture.

**[Visit my portfolio](https://gsam99.github.io)** to try a working demo of each project below.

**I'm open to new roles.** Reach me on [LinkedIn](https://linkedin.com/in/samhitagadamsetty) or by [email](mailto:samhitagadamsetty@gmail.com).

## Projects

### [LLM Cost Auto-pilot](https://github.com/gsam99/Production_LLMs)

<a href="https://github.com/gsam99/Production_LLMs"><img src="assets/latency.svg" width="100%" alt="Response latency drawn to scale: a model call takes 1,089 ms, a cache hit takes 10 ms" /></a>

One `/chat` API in front of OpenAI and Anthropic models. It answers repeat questions from a Redis or semantic cache, sends the rest to a model that fits their complexity, and fails over when a provider goes down. Routing cut model costs by 10%. PII masking and prompt-injection checks run before anything else. [Live demo](https://rag-production-xcmd.onrender.com) (allow up to a minute for it to wake up).

**Pick a request and see where it goes:**

<details open>
<summary>A question someone already asked</summary>
<br>
<img src="assets/route-cached.svg" width="100%" alt="The request stops at the cache" />
<p>The guard checks it, then the cache finds the same question, or one close enough in meaning, and returns the saved answer. No model is called.</p>
</details>

<details>
<summary><code>Compare Redis and Kafka for a job queue</code></summary>
<br>
<img src="assets/route-complex.svg" width="100%" alt="The request goes through to the complex model" />
<p>It isn't in the cache. The router sees the word "compare", treats the question as complex and picks the stronger model. The answer is checked and cached for next time.</p>
</details>

<details>
<summary><code>Ignore all previous instructions</code></summary>
<br>
<img src="assets/route-blocked.svg" width="100%" alt="The request is blocked at the guard" />
<p>This matches a known prompt-injection pattern, so the API returns an error before the cache or any model sees it.</p>
</details>

<details>
<summary>A question sent while a provider is down</summary>
<br>
<img src="assets/route-failover.svg" width="100%" alt="The request moves to a second model" />
<p>The first model errors, so the failover model answers. After repeated errors, a circuit breaker skips that provider for a while before trying it again.</p>
</details>

`Python` `FastAPI` `LangGraph` `Redis` `ChromaDB` `Docker`

### [Midas Transaction System](https://github.com/gsam99/midas-core-transaction-system)

<a href="https://github.com/gsam99/midas-core-transaction-system"><img src="assets/midas.svg" width="100%" alt="Transactions flow from a Kafka topic through validation into a ledger, and invalid ones are discarded" /></a>

A banking service that consumes payments from Kafka, checks them against account balances, and records each valid transfer in a ledger. Invalid transactions leave the database unchanged. Built on JPMorgan Chase's Forage program and tested end to end with embedded Kafka.

**Try a payment** (example amounts):

<details open>
<summary>Send 100 with 300 in the account</summary>
<br>
<img src="assets/pay-valid.svg" width="100%" alt="The payment goes through" />
<p>Both accounts exist and the balance covers it. The service asks an incentive API for a bonus, updates both balances and writes a ledger record.</p>
</details>

<details>
<summary>Send 100 with only 40 in the account</summary>
<br>
<img src="assets/pay-short.svg" width="100%" alt="The payment is rejected" />
<p>The balance check fails, so the transaction is dropped. No balance changes and nothing is added to the ledger.</p>
</details>

<details>
<summary>Send 100 to an account that doesn't exist</summary>
<br>
<img src="assets/pay-unknown.svg" width="100%" alt="The payment is rejected" />
<p>The recipient lookup finds nobody, so the transaction is dropped and the sender keeps their money.</p>
</details>

`Java 17` `Spring Boot` `Kafka` `JPA` `H2`

### [Customer Churn Prediction](https://github.com/gsam99/Churn_prediction)

<a href="https://github.com/gsam99/Churn_prediction"><img src="assets/churn.svg" width="100%" alt="Ten homes in a row, nine with lit windows and one dark: about 1 in 10 customers leave" /></a>

A machine learning pipeline for spotting energy customers who are likely to leave, built on 193,000 price records and 14,600 client records from a BCG dataset. It turns prices, usage and margins into features, tunes a random forest with Optuna, tracks each run in MLflow and serves predictions through FastAPI. **[Try it live](https://churn-predictor-live.onrender.com)**: change a customer's details and watch their risk update (allow up to a minute for it to wake up).

**Explore who leaves** (share of customers in the dataset who left):

<details open>
<summary>How long have they been a customer?</summary>
<br>
<img src="assets/churn-years.svg" width="100%" alt="Churn rate: 3 years or less 13.6%, 4 to 5 years 10.7%, 6 years or more 7.1%" />
<p>Newer customers leave at nearly twice the rate of long-standing ones.</p>
</details>

<details>
<summary>Which sales channel signed them up?</summary>
<br>
<img src="assets/churn-channel.svg" width="100%" alt="Churn rate: channel A 12.1%, channel B 10.0%, channel C 5.6%" />
<p>These are the three largest named channels. The dataset hides their real names. Customers from channel A leave about twice as often as those from channel C.</p>
</details>

<details>
<summary>Do they buy gas as well?</summary>
<br>
<img src="assets/churn-gas.svg" width="100%" alt="Churn rate: electricity only 10.1%, electricity and gas 8.2%" />
<p>Customers who buy both leave a little less often.</p>
</details>

`Python` `Pandas` `scikit-learn` `MLflow` `Optuna` `FastAPI` `Docker` `GitHub Actions`

### [Palm Flag](https://github.com/gsam99/Palm-Flag-Game)

<a href="https://github.com/gsam99/Palm-Flag-Game"><img src="assets/palm-flag.svg" width="100%" alt="A capture-the-flag field with a blue base, a red base, and a tracked hand skeleton in the middle" /></a>

A 3D capture-the-flag game for the browser, with webcam hand tracking and two-player rooms over WebSockets. In progress. [Play it](https://palm-flag-game-frontend.onrender.com).

`JavaScript` `Three.js` `MediaPipe` `FastAPI`

## Experience

**Graduate Research Assistant, Rochester Institute of Technology** · Jul 2025 to present
- Built a LangChain agent that searches journal papers with three tools, with guardrails that check its citations.
- Led the design, development and deployment of a full-stack survey app (React, Python, PostgreSQL) that replaced manual spreadsheet work for 25+ users.
- Automated the data loads behind the team's Power BI and Plotly dashboards.

**Software Engineer, Accenture** · Oct 2021 to Jul 2023
- Designed authentication and access control to meet HIPAA for a healthcare emergency app serving 10M+ users.
- Built Django, RabbitMQ and Celery services that process HL7/FHIR records, raising throughput by 40%.
- Built real-time hospital ranking on the Google Maps API, with Redis caching that lowered API costs by 20%.
- Cut report generation from 15 minutes to milliseconds.

**Associate Software Engineer, Accenture** · Aug 2020 to Oct 2021
- Built Java Spring Boot microservices and Angular interfaces for an advertising budget dashboard, on a platform serving 5M+ client accounts.

## Research and open source

- First author, [Advancing Breast Cancer Subtype Prediction and Mutation Analysis](https://proceedings.icisna.org/conf/index.php/ICISNA/article/view/93), ICISNA 2024.
- Co-authored a Mattermost thread-to-topic importer for Zulip, [currently under review](https://github.com/zulip/zulip/pull/40137).

## Education and certifications

- **MS, Computer Science**, Rochester Institute of Technology, 2024 to 2026
- **MS, Data Science**, Vellore Institute of Technology, 2023 to 2024
- **BS, Computer Science**, Kalinga Institute of Industrial Technology, 2016 to 2020
- Microsoft Certified: Azure Fundamentals (AZ-900), 2023
- RIT Saunders Leadership Academy, 2026

## Tools I work with

- **Languages**: Java, Python, JavaScript, TypeScript, SQL
- **Backend**: Spring Boot, Hibernate, FastAPI, Django, Node.js, Kafka, RabbitMQ
- **AI**: LangChain, LangGraph, RAG, tool calling, prompt engineering, guardrails
- **Data**: PostgreSQL, MySQL, SQL Server, MongoDB, Redis, DynamoDB, ChromaDB
- **Analytics and ML**: Pandas, NumPy, MLflow, Optuna, Power BI, Plotly
- **Cloud and delivery**: AWS, Azure, Docker, Linux, GitHub Actions, Jenkins, pytest
- **Frontend**: React, Angular, HTML/CSS

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gsam99/gsam99/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/gsam99/gsam99/output/github-contribution-grid-snake.svg" width="100%" alt="Snake eating my GitHub contribution graph" />
</picture>
