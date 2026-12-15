# CV -- Marek Duciuc

**Headline:** AI automation & agents for operations and support teams · build and enablement
**Location:** Ostrava, Czechia (Central European Timezone)
**Email:** marek.duciuc@gmail.com
**Phone:** +420 734 638 943
**LinkedIn:** https://www.linkedin.com/in/marekduciuc
**GitHub:** https://github.com/marekduciuc
**Website:** https://marekduciuc.github.io/

**Availability:** open to full-time roles and contracts (EMEA, remote/hybrid) and one-day AI workshops for operations teams.

**Case studies:**

- [An AI assistant for support tickets and integrations, safe by design](https://marekduciuc.github.io/case-studies/support-automation.html)
- [Disciplined agentic development: from requirement to pull request with AI agents](https://marekduciuc.github.io/case-studies/tdd-flow.html)
- [AI in the daily operations of an e-commerce fulfilment centre](https://marekduciuc.github.io/case-studies/doocan.html)
- [Elasticsearch in production: fast, stable and trusted with a bank's logs](https://marekduciuc.github.io/case-studies/elasticsearch.html)
- [From a paper manual to a Czech document: AI only where it is needed](https://marekduciuc.github.io/case-studies/manual-translator.html)

## Professional Summary

I build AI agents and automation that operations and support teams use every day, and I teach those teams to work with them. On my current contract I build Claude Code tools for a service desk: agents prepare the analysis and the change, a person approves every deployment, and production stays read-only for the AI. Before that I ran an e-shop fulfilment centre of about 40 people, where I put operational data into OpenSearch, built a stock-tracking tool the team used daily and trained about 10 colleagues in Claude Code. Behind this are 10+ years as a Java and Elasticsearch engineer and in technical support, three of them at Elastic.

## Experience

### Software company (name not disclosed)

**Integration Engineer, AI automation**
2026 – present · contract

Service desk tickets and integrations between business systems: Power Automate, Zendesk, Monday.com and Jira.

- Built a Claude Code ticket workspace: memory per ticket, focus mode, knowledge base, and an allow-listed gateway to the service desk API that can only read, add private notes and create confirmed tickets
- Built a Power Automate specialist: analysis challenged by a critic agent, build with a review loop against the request, deployment to the development environment only, documentation checked against each flow
- Human checkpoints for analysis, failed builds and every deployment; production stays read-only for the AI
- A review loop in which the tools propose improvements to themselves; 8 of 10 accepted after review

### Dookan — Ostrava, Czechia

**Head of fulfilment operations**
Oct 2025 – Apr 2026 · full-time

Management of day-to-day business operations of an e-shop fulfilment centre.

- Leading a team of approx. 40 workers
- Hiring warehouse workers
- Personal development of subordinate managers and workers
- Managing and developing relationships with suppliers
- Logistics support of strategic expansion to Germany
- Monitoring delivery KPIs
- Implementing various mechanisms to increase order fulfilment precision
- Implementation of WMS

#### Technology and automation

- Built an internal stock-tracking add-on for Google Sheets in Google Apps Script and Claude Code — in daily production use, monitoring inventory levels and triggering timely replenishment from the external warehouse
- Introduced OpenSearch as a central event store processing tens of thousands of events daily — orders, goods movements, sales, picker walking distance, packaging consumption and external data — enabling operational statistics and AI-supported decision making
- Identified a correlation between weather and brick-and-mortar footfall (moderately poor weather increased in-store purchasing, severe weather reduced it) and used it as an input for stock planning
- Automated supplier sourcing with Claude Code — the agent identified qualifying vendors and issued RFQs against my parameters (dates, technical specifications, additional services such as installation)
- Trained a team of ~10 colleagues in the effective use of Claude Code

#### Process and warehouse optimisation

- Led the incremental improvement of the in-house picking application: distinct audio feedback for correct and incorrect scans (letting pickers detect errors without looking at the screen), warehouse location support, and further usability changes driven by floor observation
- Optimised goods placement across the warehouse using ABC analysis based on sales volume, cutting the walking distance pickers cover per order
- Redesigned inbound packaging logistics: routed most box deliveries to the external warehouse and moved them to the main site together with goods, freeing significant storage capacity in the main warehouse
- Redesigned and rebuilt the packing stations by hand, replacing plain tables with purpose-built packing workstations

#### Main successes

- Establishing a 2-layer warehouse structure with an external overflow site
- Leading negotiations with shipping providers that led to savings of 500,000 CZK per year
- 99+% order fulfilment precision
- Modernisation of warehouse equipment

### Conrad Electronic Group — Ostrava, Czechia

**Java Developer**
Dec 2022 – Aug 2025 · full-time

Maintenance and development of an Elasticsearch-based search backend written in Java.

- Validation for campaigns
- Preparing data sets for POCs
- Normalising data
- Fixing various bugs

Maintenance and development of a Java-based backend for a B2B OCI-compliant web shop.

- Grafana integration for metrics and traces
- Primarily maintenance work; typical tasks were adding/removing fields for controllers and working on infrastructure such as GCP Datastore
- Maintaining GitLab pipelines
- SonarQube integration

Expertise areas: Spring Boot, Spring Web, Spring Data, microservices architecture, Docker, Kubernetes, GitLab pipelines, REST APIs, Maven, Mockito, JUnit

### Trask — Ostrava, Czechia

**Elasticsearch engineer**
Apr 2022 – Nov 2022 · full-time contract

Contract objectives: building a central log management solution for a Czech bank (name under NDA).

- Elasticsearch management and administration
- Building ingest pipelines, including Beats and Logstash
- Building dashboards and visualisations
- Configuration of role-based access and role mapping based on Active Directory groups
- Providing Kibana training for internal and external users, with the primary focus on the Analytics module

Expertise areas: Elasticsearch, Beats, Logstash, Kibana, Ansible, technical leadership, technical training

### Real-digital.de — Ostrava, Czechia

**Elasticsearch engineer**
Jan 2022 – Mar 2022 · full-time contract

Contract objectives:

- Optimise the reindexing process — reduced the duration from 3 days to a few hours
- Optimise indexing speed — set up bulk indexing, improving throughput from 20 operations per second to nearly 1800 operations per second
- Optimise search speed — employed several techniques, such as querying boolean flags instead of comparing integer values and reducing the number of queried fields; search latency decreased by 20%
- Wrote an automated performance test using the Rally performance testing framework to establish a baseline and measure results during all optimisation stages

Expertise areas: Natural Language Processing, Elasticsearch, Beats, Logstash, Kibana

### Opster — Ostrava, Czechia

**Senior Support Engineer**
Jul 2021 – Nov 2021 · full-time remote contract

Consulting performance and stability improvements through mapping optimisation, query optimisation and sharding changes.

- Deployment sizing recommendations
- Optimisation of mapping and sharding
- Hot-warm architecture implementation
- Automated data purge using ILM
- SLM implementation

Customers achieved significant operational cost reductions as a result of these changes.

I also proposed several usability improvements — for example replacing the ambiguous date format 12.01.2022 (readable as either 1 Dec or 12 Jan) with an unambiguous one. Even a minor change like this matters when information is consumed globally.

Expertise areas: Elasticsearch, Beats, Logstash, Kibana

### Elastic.co — Ostrava, Czechia

**Support Engineer II**
Jun 2018 – Jun 2021 · full-time remote contract

Providing technical support for Elastic.co customers and prospects. I assisted users in resolving issues with all components of the ELK stack, including production downtime situations handled live over Zoom.

- Issues with authentication and authorisation
- Ingestion issues, primarily due to a mismatch between data and mapping
- Oversharding
- Node disconnections due to overloading

I also proposed several improvements and enhancements to Elastic products that were eventually implemented.

Expertise areas: ILM, security, monitoring, Elasticsearch, Kibana, Logstash, Beats

### Tieto — Ostrava, Czechia

**Java Software Engineer**
Sep 2017 – May 2018 · full-time employment

Development of a web-based application for vehicle technical inspection for the Finnish government.

- Technology used: MySQL, Java SE, Spring, JPA, Hibernate, AngularJS
- Led the adoption of Agile principles on the project

### Price f(x) — Ostrava, Czechia

**Senior Consultant and Project Manager**
Apr 2017 – Aug 2017 · full-time employment

### Price f(x) — Ostrava, Czechia

**Senior Support Engineer**
Jan 2016 – Apr 2017 · full-time employment

Technical support for Pricefx customers — troubleshooting misconfigurations and server errors.

- Built a Java-based integration layer between Jira and Jitbit (CSM tool) using their REST APIs
- Built a monitoring application for internal Pricefx job execution — Java, Spring Boot, Vaadin
- Led the Confluence implementation across the organisation

Expertise areas: Java, Spring Boot, Vaadin, REST API integration, Jira, Confluence, technical support

### TopMonks — Ostrava, Czechia

**Consultant**
Jun 2015 – Dec 2015

Senior support engineer on the Pricefx project.

## Earlier Experience

2007–2015: Programmer — Tieto (IT services), HSBC (banking), Vendavo (pricing software).

- Vendavo: Senior Engineer at Philips, Eindhoven, Netherlands (Nov 2010 – Apr 2011) — implementation of Profit Analyzer, Price Manager, Deal Manager and Reporting module, data integration with SAP (Vendavo 7.1, JBoss AS, SAP NetWeaver, Oracle DB)
- Vendavo: post-go-live problem solving and additional feature implementation for clients including DuPont, 3M, Chemtura, Coleman, Dell, Dow, Eastman, Infineum, Medtronic, Seagate, Sony Ericsson and Whirlpool
- HSBC: maintaining and supporting the "hub" banking system (RPG-400, DB2); analysis of user requirements and functional specifications, delivery of technical documentation and tested code
- TietoEnator: use case reviews; modifications of the Apache JMeter performance testing tool; analysis, design and implementation of performance and automated functional test scripts (VBScript)

## Education

### University of Ostrava — Ostrava, Czechia

**Mgr. (M.Sc.) in Information Technology**
2003 – 2007

### SPŠ Kratochvílova Ostrava — Ostrava, Czechia

1999 – 2003

## Certifications

- ISTQB Foundation
- Certified ScrumMaster
- Angular (version 2.4) course certificate — angular.cz

## Skills

- **Java & backend:** Java SE, Spring Boot, Spring Web, Spring Data, JPA, Hibernate, Vaadin, REST APIs, microservices, Maven, JUnit, Mockito, MySQL, AngularJS
- **Elasticsearch / OpenSearch — Core:** index mapping, index templates, ILM, SLM, sharding & mapping optimisation, query optimisation, hot-warm architecture, deployment sizing, event-driven data modelling
- **Elasticsearch / OpenSearch — Kibana:** dashboards, visualisations, user management, AD integration, alerting / watcher
- **Elasticsearch / OpenSearch — Logstash:** ingest pipelines, pipeline design patterns
- **Elasticsearch / OpenSearch — Beats:** Filebeat (built-in modules and custom ingest), Winlogbeat, Metricbeat
- **Elasticsearch / OpenSearch — Security:** RBAC, role mapping via Active Directory, authentication & authorisation
- **Elasticsearch / OpenSearch — Performance:** Rally benchmarking
- **DevOps & tooling:** Docker, Kubernetes, GitLab pipelines, Ansible, SonarQube, Grafana (metrics & traces), GCP Datastore, Google Apps Script, Power Automate (integrations), Jira (incl. REST API), Confluence, Jitbit
- **AI:** Claude Code, agentic workflows and automation, prompt engineering, LLM integration, AI-assisted development, internal AI enablement and training
- **Leadership & business:** Team leading (up to 40 people), mentoring, people management, negotiation with partners, procurement, Agile adoption, technical training, WMS implementation, ABC analysis, KPI monitoring, operational analytics

## Languages

- Czech native · English C1 · Polish A2 (passive)
- Driving licence: category B, active driver
