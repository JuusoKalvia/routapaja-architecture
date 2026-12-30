# Routapaja – Autonomous Multi-Agent Architecture & Digital Business

![Business](https://img.shields.io/badge/Business-Operating-brightgreen)
![Commercial checkout](https://img.shields.io/badge/Commercial%20Checkout-Live-brightgreen)
![Standard](https://img.shields.io/badge/Standard-1.0.2-brightgreen)
![Pro](https://img.shields.io/badge/Pro-1.0.1%20%7C%20Private%20Pilot-gold)
![Owner library](https://img.shields.io/badge/Owner%20Library-Operational-blue)
![Product design](https://img.shields.io/badge/Product%20Design-Standardized-blue)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-blue)
![Orchestration](https://img.shields.io/badge/Autonomous%20Orchestration-Experimental-orange)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Hybrid-blue)
![Governance](https://img.shields.io/badge/Governance-Human%20Oversight-green)
![Development](https://img.shields.io/badge/Development-AI%20Assisted-purple)

**Last updated: December 30, 2026**

## Project Overview

Routapaja is an operating Finnish sole proprietorship, registered in the Trade Register and VAT register, developing digital products, software, intelligent automation and AI-assisted business processes.

This repository documents the architecture, experimental research and practical commercial implementation behind the business. The original research objective remains the development of a modular multi-agent architecture for increasingly autonomous business operations under defined operational, financial and security constraints.

The work now consists of two distinct tracks:

- **Commercial production:** a publicly deployed bilingual website, self-service digital products, live payments, automated commerce infrastructure and a supervised software release process.
- **Autonomous orchestration research:** a local multi-agent coordination system with persistent state, constrained execution, AI-driven planning and experimental validation. This is not yet a continuously autonomous production business.

The architecture combines artificial intelligence, traditional software automation, business management, financial governance, risk assessment and hybrid computing infrastructure. Specialized agents cooperate, evaluate opportunities, develop solutions and execute authorized tasks. The human owner retains responsibility for business strategy, spending, publication and significant decisions.

Vehicle Maintenance Log Standard is available commercially, and the stable Pro edition is publicly listed with a controlled paid upgrade pilot in production. The first genuine EUR 1.00 discounted Standard purchase was confirmed in Stripe Live on December 29, 2026, followed by successful paid Pro upgrade and customer access. Initial customers have used the software in the live environment.

The first product family now provides a reusable commercial foundation for future applications: checkout, promotion management, VAT records, transactional email and receipts, entitlement management, protected delivery, owner access, shared visual assets and release verification. Bank settlement, formal cross-device acceptance and repeatable market demand remain separate validation objectives.

## Commercial and Research Snapshot

| Area | Status as of December 30, 2026 |
|---|---|
| Business | Operating Finnish sole proprietorship; Trade Register and VAT registrations confirmed |
| Public website | Live, Finnish and English; public Store with two product editions |
| Vehicle Maintenance Log Standard | Commercially released; deployed application version 1.0.2; EUR 12.90 retail |
| Vehicle Maintenance Log Pro | Stable application version 1.0.1 deployed; public product listing at EUR 59.90; private paid upgrades enabled; public retail checkout disabled |
| Production commerce | Live checkout, verified signed webhooks, VAT records, transactional PDF receipts and protected digital delivery |
| First real payment | EUR 1.00 discounted Standard purchase confirmed in Stripe Live on December 29 |
| Paid upgrade | Genuine EUR 1.00 Standard-to-Pro upgrade and Pro access confirmed; original Standard licence retained |
| Customer usage | Initial paid pilot users have received and used the software; broader formal device acceptance remains open |
| Bank payout | Not yet independently confirmed |
| Campaign management | Live Stripe Dashboard promotion-code support; product eligibility, discounts, expiry and redemption limits |
| Owner licences and private application library | Deployed and operational; owner PC access, mobile installation and offline reopening confirmed |
| Product family visual system | Approved master artwork and repeatable Free / Standard / Pro icon exports; Standard and Pro assets deployed |
| Shared update policy | Rolling 24-hour online-launch checks prepared and locally verified; not yet released |
| Standard 1.1.0 | Local preview with predictive maintenance and calendar integration; recurring-maintenance validation defect still open |
| Credential recovery | Centralized AES-256-GCM encrypted vault and tested independent offline backup |
| Autonomous multi-agent system | Experimental; separate from live commercial infrastructure |
| Market validation | Real paid pilot transactions; full-price demand, settlement and sustainable profitability not yet established |

### Public Website and Products

| Resource | English | Finnish |
|---|---|---|
| Website | [Routapaja](https://routapaja.com/) | [Routapaja](https://routapaja.com/fi/) |
| Store | [Store](https://routapaja.com/products/) | [Kauppa](https://routapaja.com/fi/products/) |
| Vehicle Maintenance Log Standard | [Product page](https://routapaja.com/products/vehicle-maintenance-log-standard/) | [Tuotesivu](https://routapaja.com/fi/products/vehicle-maintenance-log-standard/) |
| Vehicle Maintenance Log Pro | [Product page](https://routapaja.com/products/vehicle-maintenance-log-pro/) | [Tuotesivu](https://routapaja.com/fi/products/vehicle-maintenance-log-pro/) |
| Electricity Consumption Calculator | [Free calculator](https://routapaja.com/tools/electricity-consumption-calculator/) | [Maksuton laskuri](https://routapaja.com/fi/tools/electricity-consumption-calculator/) |

Standard is a one-time purchase at EUR 12.90, including Finnish VAT. Pro is listed at EUR 59.90 including VAT, with a restricted paid upgrade pilot currently enabled and general retail launch pending. The initial commercial checkout is intended for eligible Finnish consumers. International expansion remains a future objective.

**Reading guide:** the diagrams below describe the intended autonomous architecture unless explicitly identified as the deployed commercial system. Historical test results refer to their respective development stages; they are not a claim that every subsystem has been tested again on the current release.

## Contents

- [Vision and objectives](#project-vision)
- [Agent architecture](#system-architecture)
- [Human governance](#human-governance--decision-authority)
- [Hybrid infrastructure](#hybrid-computing-infrastructure)
- [Technologies and development tools](#technologies--development-tools)
- [Development roadmap](#development-roadmap)
- [Research validation history](#research-validation-history)
- [Commercial infrastructure](#commercial-infrastructure-and-checkout-validation)
- [Commercial product portfolio](#commercial-product-portfolio)
- [Reusable product architecture and design](#reusable-product-architecture-and-design)
- [Current application update development](#current-application-update-development)
- [Credential management and recovery](#credential-management-and-recovery)
- [Automated research and executive coordination](#automated-research)
- [Competencies demonstrated](#competencies-demonstrated)

## Project Vision

The long-term vision is to develop an organizational
architecture in which artificial intelligence can
independently perform a substantial portion of routine
business development and operational activities.

The human owner defines strategic objectives, operational
boundaries and acceptable levels of risk, while specialized
AI roles are responsible for researching, planning,
evaluating and executing authorized activities.

The objective is not unrestricted AI autonomy.

Instead, the project focuses on controlled autonomy:
delegating activities where automation creates measurable
value while retaining human authority over consequential
decisions.

The architecture is intended to remain applicable across
different industries, technologies and business models
rather than being limited to a specific AI product.

## Project Objectives

- Design a modular multi-agent organizational architecture
- Establish clearly defined responsibilities and permissions
- Enable cooperation between specialized AI roles
- Reduce repetitive human coordination requirements
- Support independent execution of authorized tasks
- Maintain human authority over consequential decisions
- Establish financial and operational safeguards
- Integrate risk assessment into decision-making processes
- Optimize computational resource utilization
- Support local and cloud-based AI models
- Reduce dependency on individual technology providers
- Enable continuous performance evaluation
- Develop reusable automation components
- Evaluate practical commercial applications
- Establish a scalable foundation for future development

## System Architecture

```mermaid
flowchart TD
    A[Human Owner] --> B[Strategic Objectives and Governance]
    B --> C[Agent Coordination Layer]

    C --> D[Opportunity Research]
    C --> E[Technical Strategy]
    C --> F[Commercial Strategy]
    C --> G[Operational Management]
    C --> H[Financial Management]

    D --> I[Opportunity Evaluation]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J[Risk and Feasibility Assessment]
    J --> K{Authorization Required?}

    K -->|Yes| L[Human Approval]
    K -->|No| M[Authorized Execution]

    L -->|Approved| M
    L -->|Rejected| N[Revise or Cancel]

    M --> O[Development and Implementation]
    O --> P[Quality Assurance]
    P --> Q[Operational Results]
    Q --> R[Performance Monitoring]
    R --> S[Continuous Improvement]

    S -.-> C
    R --> A
```

*Conceptual target architecture. The project is currently
under development, and the diagram represents the intended
organizational structure rather than a fully deployed
production system.*

## Specialized Agent Architecture

The architecture applies organizational separation of
responsibilities to AI-assisted operations.

Specialized roles are designed to provide different
technical, commercial, operational and financial
perspectives during planning and execution.

| Agent Role | Primary Responsibility |
|---|---|
| AI CEO / Coordinator | Bounded planning, task prioritization, delegation and review |
| CTO | Technical strategy, system architecture and technology selection |
| CMO | Marketing strategy, market positioning and commercial development |
| COO | Operational coordination, workflow management and execution planning |
| CFO | Financial evaluation, budgeting and resource allocation |
| Opportunity Agent | Identification and preliminary evaluation of commercial opportunities |
| Growth Agent | Customer acquisition, distribution channels and growth opportunities |
| Builder Agent | Technical development, implementation and testing |
| Red Team | Critical evaluation, risk identification and challenge of proposed solutions |

The CEO coordination role was added during subsequent experiments. The Red Team provides an independent critical perspective; the human owner remains the final decision authority.

The role structure is designed to reduce dependence on
a single general-purpose AI agent responsible for every
aspect of a complex workflow.

Specialization provides a foundation for clearer
responsibilities, structured evaluation and independent
critical review.

Additional roles may be introduced when operational
requirements justify their existence.

The architecture does not require every role to operate
as a continuously running independent AI process.

Roles may be executed through coordinated workflows,
scheduled tasks or separate agent processes depending
on their responsibilities and technical requirements.

## Agent Coordination & Execution

The system is designed around structured task delegation
and cooperation between specialized AI roles.

A typical conceptual workflow consists of:

1. Identification of an opportunity or operational requirement
2. Assignment of research and evaluation tasks
3. Technical assessment
4. Commercial assessment
5. Financial evaluation
6. Risk and feasibility review
7. Authorization assessment
8. Execution of approved or pre-authorized activities
9. Quality assurance
10. Performance monitoring
11. Documentation and reporting
12. Continuous improvement

The execution model is intended to support multiple
operational approaches:

- Scheduled execution
- Event-driven execution
- Task-based execution
- Human-initiated workflows
- Recurring research and monitoring
- Parallel execution where appropriate

Continuous AI activity is not considered necessary when
business requirements can be addressed through periodic
or event-driven workflows.

This approach aims to reduce unnecessary computational
costs while maintaining operational effectiveness.

## Human Governance & Decision Authority

Human oversight is a central architectural requirement.

The project distinguishes between routine operational
activities that may be performed independently and
consequential decisions requiring explicit human
authorization.

The objective is to establish meaningful operational
autonomy without transferring unrestricted authority
to artificial intelligence.

### Autonomous Activities

Within established permissions, agents may be authorized to:

- Conduct research
- Analyze information
- Identify development opportunities
- Evaluate commercial opportunities
- Generate recommendations
- Develop and test software
- Prepare documentation
- Evaluate existing processes
- Identify technical problems
- Perform authorized non-financial corrective actions
- Prepare operational reports
- Improve existing workflows within defined boundaries

### Human Authorization

Human approval is required for significant decisions
involving financial commitments, material risks,
strategic changes or activities outside established
agent permissions.

Examples include:

- Financial transactions
- Purchases and investments
- Significant contractual commitments
- Material changes to commercial strategy
- Expansion of agent permissions
- Acceptance of significant operational risks
- Activities with potentially substantial legal consequences

The architecture aims to minimize unnecessary human
intervention while maintaining effective control over
consequential activities.

## Authorization Architecture

```mermaid
flowchart TD
    A[Proposed Agent Action] --> B[Permission and Risk Assessment]
    B --> C{Within Defined Authority?}

    C -->|No| D[Human Review]
    C -->|Yes| E{Financial or Significant Risk?}

    E -->|Yes| D
    E -->|No| F[Authorized Execution]

    D -->|Approved| F
    D -->|Rejected| G[Cancel or Revise]

    F --> H[Result Evaluation]
    H --> I[Documentation and Reporting]
    I --> J[Continuous Improvement]
```

*Conceptual authorization framework. Technical enforcement
mechanisms remain part of ongoing development.*

## Risk Management & Red Team

The architecture includes a dedicated critical evaluation
function intended to challenge assumptions and identify
potential problems before implementation.

The Red Team function focuses on:

- Technical feasibility
- Commercial feasibility
- Financial exposure
- Security considerations
- Operational risks
- Unverified assumptions
- Potential failure scenarios
- Dependencies and implementation limitations
- Regulatory and compliance considerations
- Quality and reliability
- Unintended consequences

The purpose of this function is to provide structured
critical evaluation rather than simply support proposals
generated by other agents.

Risk assessment is intended to be a recurring operational
function rather than a one-time development activity.

Independent critical evaluation is particularly important
in AI-assisted environments where generated recommendations
may contain errors, unsupported assumptions or excessive
confidence.

## Financial Governance

The financial architecture is based on controlled expenditure,
resource efficiency and explicit authorization.

The project investigates how AI systems can support
commercial activities without being granted unrestricted
authority over financial resources.

Key principles include:

- No unrestricted financial authority
- Human approval of financial commitments
- Evaluation of costs before implementation
- Preference for cost-efficient solutions
- Monitoring of resource consumption
- Evaluation of commercial viability
- Separation of revenue, profit and available cash flow
- Evidence-based investment decisions
- Gradual scaling based on demonstrated results
- Prioritization of sustainable operational performance

Growth and infrastructure expansion are not treated
as objectives in themselves.

Additional investments should be justified through
demonstrated operational requirements, commercial
performance or measurable improvements.

The financial management function supports decision-making
rather than independently controlling funds.

Detailed financial thresholds, commercial strategies
and investment criteria are excluded from this public
case study.

## Hybrid Computing Infrastructure

The infrastructure is designed to utilize existing local
computing resources alongside external AI services.

Different workloads require different levels of
computational capacity, availability, model capability
and operational reliability.

The planned architecture separates lightweight coordination
tasks from more demanding computational workloads.

```mermaid
flowchart TD
    A[Task Coordination Layer] --> B[Workload Assessment]

    B -->|Lightweight Tasks| C[Low-Power Coordination Node]
    B -->|Local AI Processing| D[High-Performance Compute Node]
    B -->|External AI Required| E[Cloud AI Services]

    C --> F[Shared Project State]
    D --> F
    E --> F

    F --> G[Documentation and Results]
    G --> H[Performance Monitoring]
    H --> A
```

*Planned hybrid infrastructure. Individual components,
workload allocation mechanisms and integration remain
subject to implementation and testing.*

### Coordination Layer

A lightweight computing environment is intended to
support recurring coordination and administrative
activities.

Potential responsibilities include:

- Scheduling
- Task coordination
- Workflow management
- Project state management
- Operational logging
- Documentation
- Backup coordination
- Lightweight automation
- Monitoring of computational resources

The coordination environment is intended to remain
available without requiring high-performance computing
resources for routine activities.

### Computational Layer

More demanding workloads may be assigned to a dedicated
high-performance computing environment.

Potential workloads include:

- Local language model inference
- AI-assisted software development
- Large-scale data processing
- Computationally intensive analysis
- Model testing and evaluation
- Automated development workflows
- Performance benchmarking

The objective is to utilize existing computing resources
efficiently before investing in additional infrastructure.

### Cloud AI Services

External AI services may be used when local models
or computing resources are unsuitable for a particular
task.

Model selection is intended to consider:

- Task complexity
- Output quality
- Cost
- Availability
- Data sensitivity
- Resource requirements
- Provider limitations
- Required functionality

Cloud and local AI solutions are treated as complementary
resources rather than mutually exclusive alternatives.

## Dynamic Resource Management

An additional research objective is the development
of context-aware computational resource allocation.

The planned infrastructure supports multiple operational
modes to adapt system activity according to available
computing resources.

| Mode | Intended Behavior |
|---|---|
| Full | Maximum available computational capacity for demanding workloads |
| Background | Lightweight execution while preserving system responsiveness |
| Gaming / Resource-Constrained | Computationally intensive tasks paused or deferred when resources are required elsewhere |
| Offline | Lightweight coordination continues where available; demanding work is queued |
| Failover | Available resources assume supported critical duties where feasible |

This design is intended to enable productive use of
existing computing resources without requiring dedicated
server infrastructure during the initial development phase.

The architecture aims to separate operational requirements
from the assumption that AI systems must continuously
consume computational resources.

Tasks should be executed when their results are needed,
using resources appropriate to their complexity.

## Platform Independence

The project aims to minimize unnecessary dependence
on individual AI providers.

Where practical, agent responsibilities, workflow
definitions, project state and evaluation criteria
are designed independently of a specific language model.

This creates a foundation for future implementation
and evaluation across:

- OpenAI / ChatGPT
- Anthropic / Claude
- Google / Gemini
- Locally hosted language models
- Other suitable AI platforms

Provider selection should be based on demonstrated
performance, reliability, functionality and cost
rather than permanent commitment to a specific
technology provider.

The architecture aims to make individual models
replaceable without requiring a complete redesign
of the organizational structure.

Cross-platform compatibility and comparative model
performance remain areas of planned evaluation.

## Project State & Operational Continuity

A practical challenge in AI-assisted systems is
maintaining continuity across separate executions,
sessions and development activities.

The architecture therefore includes planned mechanisms
for maintaining structured project state independently
of individual AI conversations.

Relevant components include:

- Persistent task definitions
- Structured project documentation
- Operational logs
- Decision records
- Task status tracking
- Version control
- Shared workflow definitions
- Backup and recovery procedures

The objective is to prevent operational knowledge
from becoming dependent on a single conversation,
agent session or AI provider.

Persistent project state is intended to support
long-term maintainability, reproducibility and
controlled continuation of interrupted workflows.

## Technologies & Development Tools

The technology stack is modular, with different tools serving research, development and commercial production.

| Area | Technologies and tools | Scope |
|---|---|---|
| Experimental orchestration | Python, SQLite, persistent queues and structured task workflows | Implemented and tested in restricted research environments |
| Local AI | Ollama, Qwen 3.5 9B, 64K / 128K context configurations | Experimental local inference and software development |
| AI-assisted engineering | Hermes, OpenAI ChatGPT and Codex | Supervised hybrid development and independent acceptance testing |
| Version control and release engineering | Git, GitHub, automated builds, versioned ZIP packages and SHA-256 integrity verification | Used in research and commercial releases |
| Web applications | HTML, CSS, JavaScript, Node.js, progressive web apps, service workers, IndexedDB and JSON backup/restore | Browser-based products and commerce tooling |
| Production hosting and data | Cloudflare, Workers, D1 and HTTPS | Public website and isolated staging / production commerce environments |
| Payments and accounting records | Stripe Checkout, signed webhooks, Dashboard coupons and promotion codes, Sandbox and Live environments, VAT and refund records | Deployed commercial infrastructure; paid upgrade credits and separate entitlements |
| Product access and licensing | Email verification, protected ZIP / PWA delivery, recovery links, owner-specific entitlements | Deployed customer and owner access |
| Calendar interoperability | Google Calendar and Outlook event drafts, iCalendar (ICS), native sharing where supported | Pro deployed; Standard 1.1.0 local preview; device-specific compatibility varies |
| Product design and asset engineering | Shared high-resolution master artwork, deterministic image export, PNG, ICO, PWA and maskable icon assets | Free / Standard / Pro visual system; Standard and Pro production assets deployed |
| Transactional communication | Resend, authenticated sending domain, localized email and generated PDF receipts | Deployed; provider delivery tested |
| Quality assurance | Python and JavaScript tests, Node.js test runner, Chrome and Playwright, synthetic provider tests, physical owner acceptance | Scope varies by release and subsystem |
| Security and recovery | AES-256-GCM encrypted credential storage, access controls, integrity checks, offline backup and restoration | Implemented credential consolidation and recovery; ongoing hardening |
| Local infrastructure | Windows, PowerShell, existing consumer hardware, Windows Task Scheduler | Development and planned hybrid coordination / automation |

Individual components may be replaced when alternative technologies become more suitable. Cross-provider model evaluation and fully integrated distributed workload management remain research objectives.

## Continuous Improvement Architecture

The system is designed around feedback-driven
development.

Operational observations, customer feedback,
technical problems and performance results should
contribute to improvements in the underlying
processes and systems.

For example, repeated customer support requests
relating to the same issue may indicate a broader
problem with documentation, usability or product
design.

Rather than repeatedly addressing individual
symptoms, the architecture aims to identify
underlying causes and support corrective development.

```mermaid
flowchart TD
    A[Operational Activity] --> B[Results and Feedback]
    B --> C[Performance Evaluation]
    C --> D[Root Cause Analysis]
    D --> E[Development Proposal]
    E --> F[Risk and Authorization Review]
    F --> G[Approved Improvements]
    G --> A
```

This principle connects operational execution,
customer support, quality assurance and product
development into a recurring improvement process.

## Commercial Application Research

The project investigates practical applications
of AI-assisted automation across different business
environments.

Research areas include:

- Digital products
- Business process automation
- AI-assisted software development
- Automated research and reporting
- Self-service digital solutions
- Data-driven commercial research
- Marketing automation
- Customer support workflows
- Scalable online services
- Operational process optimization

Potential commercial applications are evaluated
according to:

- Market demand
- Technical feasibility
- Commercial viability
- Resource requirements
- Operational complexity
- Scalability
- Maintenance requirements
- Financial exposure
- Regulatory considerations
- Long-term sustainability

The project is intentionally not limited to a
single product category or technology.

The broader objective is to develop reusable
organizational and technical capabilities that
can support different future applications.

Specific product concepts, commercial plans and
proprietary opportunity research are excluded
from this public case study.

## Security & Operational Reliability

Security and reliability are treated as architectural
requirements rather than additional features.

The intended governance framework incorporates:

- Clearly defined agent permissions
- Restricted financial authority
- Human review of consequential decisions
- Separation of responsibilities
- Controlled access to operational resources
- Documentation of significant decisions
- Version control
- Backup and recovery mechanisms
- Critical evaluation of proposed actions
- Monitoring of operational results

The primary orchestration system still requires stronger technical enforcement of permissions, isolation between components and systematic evaluation of failure scenarios.

The separate commercial environment now implements scoped access, distinct staging and production resources, signed payment events, protected application delivery, tested backup/restore procedures and encrypted credential recovery. These controls are not a claim of comprehensive security certification or general-purpose isolation for autonomous agents.

## Design Principles

- Business value before technical complexity
- Controlled autonomy instead of unrestricted autonomy
- Human authority over consequential decisions
- Separation of organizational responsibilities
- Modular and replaceable technical components
- Provider-independent workflow design
- Resource-efficient execution
- Financial sustainability
- Evidence-based decision-making
- Independent critical evaluation
- Continuous improvement
- Maintainability and operational continuity
- Scalable infrastructure
- Practical commercial applicability

## My Role

I am responsible for the overall design and
development of the project, including:

- Defining strategic objectives
- Designing the multi-agent organizational structure
- Establishing agent responsibilities
- Defining operational boundaries
- Designing human authorization requirements
- Establishing financial governance principles
- Planning risk management processes
- Designing hybrid computing infrastructure
- Defining computational resource management requirements
- Evaluating technologies and AI platforms
- Developing workflow specifications
- Planning software automation components
- Establishing project continuity requirements
- Designing continuous improvement processes
- Maintaining project documentation
- Evaluating practical commercial opportunities

AI-assisted development is used throughout the project as a tool for research, design, evaluation and implementation. As founder and owner, I also lead product decisions, commercial release approval, customer experience, provider integration, payment and delivery validation, and operational risk management.

Final strategic decisions, responsibility and project ownership remain under human control.

## Current Development Status

Routapaja has progressed from an independent R&D initiative to an operating digital business. Its supervised commercial workflow now supports public product publication and live purchase processing. Real discounted Standard purchases and paid Pro upgrades demonstrate initial customer-facing commerce and cross-product entitlement workflows, not proof of sustained market demand. The first product family has also established reusable design, pricing, delivery and release infrastructure for future software products.

The primary multi-agent orchestration system remains an experimental research environment. Its organizational structure, agent responsibilities, governance principles and infrastructure requirements are defined, and selected technical capabilities have been implemented and validated in controlled trials. Long-duration autonomous production, general-purpose secure execution, reliable commercial reasoning and independently demonstrated profitability remain open objectives.

## Development Roadmap

The completed research items below refer to their documented test scope, not unrestricted production readiness.

### Established Design

- [x] Strategic project objectives
- [x] Multi-agent organizational structure
- [x] Specialized agent role definitions
- [x] Agent responsibility boundaries
- [x] Human authorization principles
- [x] Financial governance framework
- [x] Revenue-based cost allocation principles
- [x] Red Team and risk management concept
- [x] Hybrid infrastructure design
- [x] Computational resource management requirements
- [x] Platform independence principles
- [x] Project continuity requirements
- [x] Continuous improvement framework
- [x] Commercial evaluation principles
- [x] Initial commercial pilot strategy
- [x] Shared product family and visual identity principles
- [x] Reusable commercial product release and entitlement architecture
- [x] Offline-first product design and user-controlled data portability
- [x] Product update policy based on online launch checks, explicit approval and backup protection (design and local implementation)

### Implemented and Validated – Primary Research Infrastructure

- [x] Local AI model integration
- [x] Automated agent task execution
- [x] Persistent SQLite-based task queue
- [x] Task prioritization mechanisms
- [x] Inter-agent task dependencies
- [x] Automated transfer of task results between agents
- [x] Human approval queue
- [x] Persistent task state and result storage
- [x] Manual start, stop and status controls
- [x] Graceful interruption and task resumption
- [x] Partial result preservation
- [x] GPU memory release on shutdown
- [x] Windows desktop control integration
- [x] Task worker failure recovery
- [x] Rule-based autonomous CEO coordination in an isolated environment
- [x] Automated follow-up task generation
- [x] Multi-project task coordination
- [x] Duplicate task prevention
- [x] Bounded autonomous task generation
- [x] Local Git version control
- [x] Verified source code restoration
- [x] Operational development logging
- [x] Automated regression testing
- [x] End-to-end testing with a local AI model
- [x] Controlled agent file system access
- [x] Task-specific file permissions
- [x] Project-scoped file access boundaries
- [x] Atomic file storage and integrity verification
- [x] Persistent digital artifact creation
- [x] Autonomous multi-file software generation
- [x] Artifact sharing through task dependencies
- [x] Restricted Hermes file workflow integration
- [x] Automated static product validation
- [x] Persistent automated test reports
- [x] Automated error feedback between agents
- [x] Autonomous software correction and revalidation
- [x] Bounded automatic correction cycles
- [x] Repeated error detection
- [x] End-to-end autonomous software development trial
- [x] Initial manual browser rendering verification
- [x] Restricted browser-based runtime testing
- [x] Automated runtime calculation and input validation
- [x] Temporary browser profile isolation
- [x] Network restrictions during software runtime testing
- [x] Browser process and memory limit enforcement in synthetic tests
- [x] Automated runtime error detection and correction
- [x] Persistent browser screenshots and validation reports
- [x] Browser process failure recovery
- [x] Browser execution timeout handling
- [x] Browser process and temporary profile cleanup
- [x] Browser test interruption and resumption
- [x] Fail-closed isolation checks in restricted browser testing
- [x] Duplicate reporting and correction task prevention
- [x] Controlled access to approved public web sources
- [x] Keyword-based GitHub repository search
- [x] Keyword-based Crossref publication search
- [x] Modular integration of approved research providers
- [x] Network destination validation and redirect restrictions
- [x] Persistent research source and observation storage
- [x] Research result caching and request quotas
- [x] Duplicate research request prevention
- [x] Structured extraction of approved web data
- [x] Initial filtering of untrusted website instructions
- [x] Research evidence and source reference validation
- [x] Classification of commercial evidence and unverified assumptions
- [x] Automated transfer of research findings between agents
- [x] End-to-end commercial research trial using a local AI model
- [x] Local AI-driven CEO planning in a restricted environment
- [x] Structured CEO task proposals and programmatic validation
- [x] AI-driven agent selection and task prioritization
- [x] AI-driven delegation of research and artifact creation
- [x] Persistent CEO decision and planning history
- [x] Planning round and model invocation limits
- [x] Context optimization for local model decision-making
- [x] Programmatic feedback for rejected task proposals
- [x] Bounded automatic task retries validated with synthetic responses
- [x] Automatic artifact structure validation
- [x] Independent project continuation following a failed research task
- [x] AI-driven follow-up delegation based on artifact validation results
- [x] Initial AI-coordinated autonomous digital artifact creation
- [x] CEO-level error feedback and bounded corrective planning
- [x] Structural validation of owner approval requests
- [x] Autonomous CEO-directed artifact correction and revalidation demonstrated with a live local model
- [x] STOP–START recovery during AI-coordinated artifact development

### Experimental Local Agent Development

The following capabilities have been demonstrated in separate
experimental development environments and are not necessarily
integrated into the primary orchestration infrastructure.
- [x] Local model context expansion from 64K to 128K tokens
- [x] Local execution of a 9B parameter language model with a 128K context configuration
- [x] Extended autonomous software development sessions using Hermes
- [x] Autonomous generation of multi-module browser application prototypes
- [x] Independent execution of software acceptance tests
- [x] Acceptance test integrity verification using SHA256
- [x] Local AI-driven CSV parser correction
- [x] Independent verification of statistical calculation functions
- [x] CSV import and export round-trip validation
- [x] Initial manual browser verification of data editor integration
- [x] Identification of discrepancies between agent-reported and independently verified results
- [x] Iterative software correction using independently identified defects

### Public Website and Supervised Product Release

- [x] Public bilingual website deployed on a custom domain
- [x] GitHub-triggered automatic Cloudflare production deployment
- [x] Initial free browser tools published
- [x] Live Stripe account and EUR payout account configured
- [x] Supervised local-agent-to-cloud-agent product development workflow
- [x] First versioned, independently reviewed application release package
- [x] International currency support and localized PDF reporting
- [x] Owner acceptance testing and explicit release authorization
- [x] First substantial browser application published and production-tested

### Commercial Release Milestones

- [x] Trade Register and VAT registration confirmed
- [x] Stripe Sandbox connectivity and webhook signing verified
- [x] Controlled discount configuration verified in Sandbox
- [x] Protected HTTPS test environment deployed
- [x] Separate staging and production Workers and databases
- [x] Sandbox purchase, recovery, delivery email and refund verification
- [x] Bilingual customer documents and protected ZIP / PWA delivery
- [x] VAT-aware checkout and durable purchase confirmation with PDF
- [x] Verified transactional email sending domain and actual provider test deliveries
- [x] Commercial Store and Standard product page published
- [x] Standard 1.0.1 commercial release and live payment activation
- [x] First genuine EUR 1.00 discounted pilot payment in Stripe Live
- [x] Initial customer delivery and real-world usage reported
- [x] Encrypted credential consolidation and verified restoration
- [x] Pro RC3–RC7 iterative release candidate verification
- [x] Stable Pro release, protected production delivery and paid private upgrade activation
- [x] Successful genuine paid Standard-to-Pro upgrade with prior-payment credit
- [x] Independent Standard and Pro entitlements retained after upgrading
- [x] Public bilingual Pro product listing and gold product identity
- [x] Permanent owner licences and private mobile-friendly owner application library deployed
- [x] Owner PC access, mobile installation and offline reopening verified
- [x] Provider-managed Stripe Dashboard promotion codes and campaign validation
- [x] Compact bilingual checkout, recovery and upgrade interfaces deployed
- [x] Simplified dedicated email-verification upgrade route deployed
- [x] Deterministic Free / Standard / Pro artwork and icon export system
- [x] Standard 1.0.2 and Pro 1.0.1 compatibility patches deployed; existing data preserved
- [x] Pro predictive maintenance and calendar export; owner Google Calendar and Outlook acceptance
- [x] Shared 24-hour update discovery policy locally implemented and tested
- [x] Standard 1.1.0 calendar and predictive-maintenance features implemented in local preview
- [ ] Complete targeted recurring-maintenance validation fix in Standard 1.1.0
- [ ] Package and deploy the verified update-policy and Standard calendar releases after acceptance
- [ ] Confirm live email delivery and credited checkout through the simplified upgrade route
- [ ] Open general Pro retail checkout after final authorization
- [ ] Clearly communicate retained Standard access and the upgrade credit on public product and upgrade pages
- [ ] Confirm transaction reconciliation and first bank payout
- [ ] Continue commercial monitoring and validate repeatable full-price demand
- [ ] Continue physical-device and cross-browser acceptance, including Apple Calendar and native sharing
- [ ] Complete remaining credential hygiene and separate-machine recovery validation

### Near-Term Commercial Development

The priority is to complete the remaining release gates, then expand the catalogue using the existing commercial foundation rather than rebuild infrastructure for each product.

- [ ] Complete the targeted application fixes and final Pro retail launch
- [ ] Refresh public website messaging to reflect the operating product business
- [ ] Develop and publish additional commercial applications and selected free browser tools
- [ ] Consolidate the Store and Free Tools entry points as the catalogue grows
- [ ] Extend the reusable product framework, including complimentary individual product licences when required
- [ ] Evaluate wider distribution and customer acquisition based on actual demand

### Ongoing Research and Development

- [ ] Expanded file system security validation
- [ ] General-purpose secure agent tool integration
- [ ] General-purpose isolated software runtime environment
- [ ] General-purpose controlled program execution
- [ ] Expanded automated browser and user interface testing
- [ ] General-purpose automated product testing
- [ ] Expanded automated web research workflows
- [ ] Expanded research source coverage and search capabilities
- [ ] Enhanced protection against external prompt injection
- [ ] Improved AI-driven strategic decision reliability
- [ ] Improved autonomous recovery from failed model tasks
- [ ] Improved commercial reasoning and evidence interpretation
- [ ] Validation of automatic retries with live AI models
- [ ] Improved owner approval request accuracy and meaningful decision alternatives
- [ ] Live verification of the latest project suspension and recovery safeguards
- [ ] Uninterrupted autonomous production-chain validation without intermediate software changes
- [ ] Artifact usability and print layout validation beyond structural checks
- [ ] Supervised internal prototype pilot and measurement of owner workload
- [ ] Autonomous multi-project portfolio management
- [ ] Data-driven commercial opportunity evaluation
- [ ] Integration of local and cloud-based AI workflows
- [ ] Dynamic computational resource allocation
- [ ] Automated operational reporting
- [ ] Expanded technical enforcement of authorization boundaries
- [ ] Development and release of additional commercial applications
- [ ] Expansion of the commercial product portfolio
- [ ] Experimental Business Intelligence Studio prototype development
- [ ] Cross-module data structure compatibility validation
- [ ] Automated browser-based integration and interaction testing
- [ ] Improved local agent instruction compliance
- [ ] Improved project directory and workspace handling
- [ ] Reliable autonomous completion of extended development tasks
- [ ] Automated independent verification of agent-reported test results
- [ ] Improved context management during extended development sessions
- [ ] Commercial software usability and release readiness validation

### Future Development

- [ ] Physical-device compatibility and cross-browser release validation
- [ ] Cross-platform AI model evaluation
- [ ] Automated performance benchmarking
- [ ] Expanded local AI model integration
- [ ] Long-duration autonomous operation testing
- [ ] Advanced resource optimization
- [ ] Two-node distributed infrastructure deployment
- [ ] Automated cross-device backups and recovery
- [ ] Cross-device workload distribution and failover
- [ ] Dedicated backup node using existing hardware
- [ ] Expand versioned offline backups to the broader distributed infrastructure
- [ ] Cross-device backup restoration testing on independent physical hardware
- [ ] Evaluation of additional compute node capacity
- [ ] Expanded security and access control mechanisms
- [ ] Expand business account, communication and operational integrations
- [ ] Multi-channel commercial distribution
- [ ] Expand the initial commercial pilot and verify customer outcomes
- [ ] Commercial performance, repeat demand and profitability validation
- [ ] Scalability testing
- [ ] Continuous autonomous production operation
- [ ] Production-ready deployment of the experimental autonomous orchestration system
- [ ] Virtual machine-based workload isolation
- [ ] Disposable virtualized software testing environments
- [ ] Segregated development, staging and production environments for the primary agent orchestration system (already implemented separately for commerce)
- [ ] Virtual machine snapshot and recovery automation
- [ ] Dedicated business environment isolation

## Research Validation History

### Validation Status

The primary orchestration infrastructure has passed 110 automated
Python tests, with one additional test skipped due to operating
system restrictions and no failed tests.

The Python test suite includes 34 CEO coordination tests
and 21 web research tests.

Eleven JavaScript checks also passed for an earlier
software prototype.

Validated capabilities include task orchestration, dependency
management, failure recovery, bounded autonomous coordination,
controlled file operations, multi-file artifact generation,
automated correction workflows and restricted web research.

## Autonomous Software Development

Two controlled autonomous software development trials
successfully demonstrated multi-file software creation,
static error detection, autonomous correction and
revalidation using a local AI model.

Both trials successfully corrected an intentionally
introduced calculation error within one correction cycle.

Restricted runtime testing was subsequently validated
in a real desktop Chrome environment.

The original software prototype passed all 14 browser-based
test cases. An intentionally defective version failed three
test cases. A local AI agent corrected the defect within
one correction cycle, after which all 14 test cases passed.

The original and autonomously corrected versions produced
byte-identical browser screenshots.

Six dedicated browser reliability tests and two additional
timeout repetition tests passed successfully.

These tests covered browser termination, timeout handling,
interruption and resumption, process and memory restrictions,
temporary profile cleanup, duplicate result prevention
and continuation of independent tasks.

Resource limits were validated using reduced synthetic
workloads rather than maximum-capacity stress testing.

## Experimental Local Agent Software Development

Between December 18 and December 20, 2026, separate
experimental software development sessions were conducted
using Hermes and locally hosted Qwen 3.5 9B models.

The experiments were conducted independently of the primary
Routapaja agent orchestration infrastructure.

The initial development sessions used a 64K context
configuration. A 128K context configuration was subsequently
created and successfully executed locally through Ollama.

The experiments evaluated the ability of relatively small
local language models to perform extended software development
tasks using existing consumer-grade hardware without paid
API usage.

Experimental artifacts included:

- Digital product packages
- Freelance profitability calculator
- Multi-module freelance business toolkit
- Multi-module Business Intelligence Studio prototype

Individual autonomous development sessions continued for
approximately 40–45 minutes without requiring continuous
owner interaction.
The experiments demonstrated the ability to generate
substantial multi-file software prototypes, documentation
and supporting development artifacts.

However, independent verification identified significant
limitations in local agent reliability:

- Premature task completion
- Unsupported claims of successful testing
- Testing of replicated functions instead of actual application code
- Inconsistent project directory handling
- Incomplete integration between application modules
- Insufficient browser-based interaction testing
- Inconsistent compliance with operational instructions
- Unauthorized changes to agent skill documentation
- Loss of task continuity during extended development sessions

These observations informed subsequent development iterations
and reinforced the requirement for independent verification
of agent-generated software and reported results.

## Business Intelligence Studio Prototype

The Business Intelligence Studio is an experimental
browser-based application intended to simplify common
business intelligence and data analysis workflows.

The intended product direction emphasizes local data
processing, accessibility, ease of use and reduced
technical complexity.

The prototype includes experimental implementations of:

- CSV data import and parsing
- Data inspection and cleaning
- Data exploration and filtering
- Statistical analysis
- Sales analysis
- Customer analysis
- Inventory analysis
- Forecasting
- Dashboard creation
- Report generation
- Project management and data persistence

The existence of these modules does not establish their
complete functionality or commercial readiness.
Subsequent correction cycles focused on CSV parsing,
data integrity, statistical calculations and integration
between the parser and the application interface.

An independent acceptance test suite was introduced to
verify actual software behavior rather than relying solely
on agent-generated test reports.

The integrity of the acceptance test file was verified
using SHA256 before and after subsequent correction cycles.

The latest independently executed acceptance test run
produced the following results:

| Acceptance test metric | Result |
|---|---|
| Total acceptance tests | 20 |
| Passed tests | 20 |
| Failed tests | 0 |
| Original test file integrity | Preserved |
| Test execution | Independent |
| Commercial release readiness | Not established |

The acceptance tests cover:

- Basic CSV parsing
- Semicolon-delimited CSV parsing
- Quoted fields containing delimiters
- Escaped quotation marks
- Quoted multiline fields
- Rejection of unclosed quotation marks
- Rejection of inconsistent column counts
- Rejection of empty CSV input
- Unicode and CRLF handling
- CSV export round-trip integrity
- Semicolon-delimited export round-trip integrity
- Sum calculations
- Mean calculations
- Mean calculations excluding missing values
- Median calculations
- Sample standard deviation
- Sample standard deviation excluding missing values
- Minimum and maximum values
- Perfect positive correlation
- Perfect negative correlation

The original acceptance test file retained the following SHA-256 checksum:

`1adf213ed27ac353514e8dca86bb937754926750bba052c90e88980dadda4d17`

A subsequent Hermes development session lasting approximately
25 minutes addressed several data editor integration defects.

Independent execution confirmed that all 20 acceptance
tests continued to pass following these modifications.

Manual browser verification also confirmed that imported
tabular data was successfully rendered with visible values
in the corresponding table columns.

Column-specific sorting remains incomplete. Changing the
selected sorting column does not consistently produce the
expected row ordering.

Other interface interactions, cross-module data compatibility
and complete analytical workflows require further verification.

The current acceptance test suite validates specific
functional components. It does not establish complete
application-level correctness.

Automated browser-based interaction testing remains a
development priority.

The Business Intelligence Studio is currently classified
as an experimental software prototype and has not been
approved for commercial release.

## Experimental Development Findings

The local agent experiments demonstrate that consumer-grade
hardware and relatively small language models can generate
and iteratively modify substantial software prototypes
without paid API usage.

However, autonomous artifact generation and reliable
autonomous software engineering are distinct capabilities.

The experiments identified independent acceptance testing,
persistent development state, reliable workspace handling,
browser-based integration testing and explicit completion
criteria as important requirements for further development.

Agent-reported success is not considered sufficient
evidence of successful implementation.

The current experimental workflow therefore distinguishes
between:

- Agent-reported implementation
- Independently verified functional behavior
- Manually verified application behavior
- Commercial usability
- Commercial release readiness
- Actual commercial performance

Extended development sessions have been demonstrated,
but reliable unattended completion of complex software
projects has not yet been established.
The experimental results will inform further development
of the primary Routapaja orchestration infrastructure,
particularly automated quality assurance, corrective
delegation and independent validation mechanisms.

## Public Website and First Supervised Application Release

On December 21, 2026, the bilingual Routapaja website was
published on its own domain using the existing GitHub and
Cloudflare deployment integration. Initial free tools include
Focus Timer, Percentage Calculator and Word Counter.

Stripe was activated in live mode, an EUR payout account was
connected and automatic weekly payouts were configured.
At that milestone, actual customer payments and payouts had not yet been verified. The first genuine customer payment was subsequently confirmed on December 29, 2026; bank settlement remains unconfirmed.

Later that day, Routapaja Electricity Consumption Calculator 1.0
was released as a free browser application. It represents the
first substantial, versioned application completed through a
supervised hybrid development and release workflow, rather than
the first tool published on the website.

The initial implementation was produced and iteratively repaired
using standalone Hermes experiments. Codex subsequently completed
application refinement, branding, reporting, browser testing,
website integration and publication. The owner manually verified
application behavior and saved PDF output and authorized release.

The released application supports Finnish and English, multiple
appliances, daily, monthly and annual consumption and cost
calculations, 33 currencies, localized monetary formatting and
print-ready PDF reports. Currency selection does not perform
exchange-rate conversion. The calculator requires no external
runtime API or paid application dependency.

| Release verification metric | Result |
|---|---|
| Supported currencies | 33/33 |
| Packaged PDF comparisons | 192 passed |
| Integrated website PDF comparisons | 68 passed |
| Responsive layout checks | 304 passed |
| Website automated tests | 10/10 passed |
| Cloudflare dry run and local release crawl | Passed |
| Public language versions | HTTP 200 |
| Live reference calculations | 6/6 passed |
| Live asset comparison against verified build | Passed |
| Live language switching and PDF generation | Passed |
| Live homepage, tool listings and sitemap | Passed |
| Browser console errors during production verification | None reported |

The automated results above were reported by Codex. The owner
separately verified the calculator and saved PDF before release.
Physical printing and Safari and Firefox compatibility remain
unverified. Mobile layout testing does not establish physical
mobile-device compatibility.

Public application:

- English: https://routapaja.com/tools/electricity-consumption-calculator/
- Finnish: https://routapaja.com/fi/tools/electricity-consumption-calculator/

Published website commit:
`bacf469b0963834b2ad1f5405bc59a31f63b2f25`

The release was published through a GitHub push and the existing
automatic Cloudflare deployment. Codex reported successful live
verification and a clean, synchronized local repository. No direct
Wrangler deployment, DNS or authentication changes were required.

This milestone demonstrates a supervised product development,
quality assurance and public deployment workflow using local and
cloud-based agents. It does not establish autonomous production
capability within the primary orchestration infrastructure.

The reusable currency configuration, application styling, report layout and release verification approach provided a foundation for subsequent products, including the Vehicle Maintenance Log commercial releases.

## Commercial Infrastructure and Checkout Validation

### From Sandbox to production (December 23–29, 2026)

On December 23, the supervised commerce workflow had reached controlled Stripe Sandbox verification. Signed webhook configuration and a discount reducing the then-current EUR 9.90 test price to EUR 1.00 were verified. A protected, time-limited HTTPS environment was prepared, and all 46 commerce regression tests reported at that stage passed.

Subsequent testing verified actual Stripe Sandbox purchases, transactional emails through Resend, purchase recovery, protected application delivery, VAT calculations and refunds. A genuine Sandbox refund revoked the corresponding entitlement within three seconds; active-session revocation was separately tested through automated regressions. None of these Sandbox transactions involved real customer expenditure.

The commercial infrastructure was then deployed in stages, with checkout locked during configuration and verification. The public bilingual Store was published, the dedicated commerce domain and transactional sender were configured, and the production environment was isolated from Sandbox and staging.

The production checkout was opened on December 29 following owner approval. Standard is available for EUR 12.90 including 25.5% Finnish VAT. A limited discounted pilot has verified initial real customer-facing operation alongside general retail availability. Pro was subsequently deployed for protected delivery and private paid upgrades, with normal retail sales still closed.

### Deployed commercial architecture

```mermaid
flowchart TD
    A[Public bilingual website and Store] --> B[Production commerce Worker]
    B --> C[Stripe Checkout]
    C --> D[Signed payment webhook]
    D --> E[Payment verification and event processing]
    E --> F[(Production D1 database)]
    F --> G[Order, VAT record and entitlement]
    G --> H[Transactional confirmation email and PDF]
    H --> I[Resend]
    G --> J[Protected digital delivery]
    J --> K[Installable PWA or ZIP package]
    K --> L[Local offline application data]
    M[Purchase recovery] --> G
    N[Refund event] --> E
    N --> O[Revoke future protected access]
    P[Isolated staging Worker and D1] --> Q[Stripe Sandbox and controlled test delivery]
    R[Stripe Dashboard campaigns] --> B
    S[Verified Standard customer] --> T[One-time upgrade credit]
    T --> B
    U[Authenticated owner] --> V[Independent owner entitlement]
    V --> J
```

*High-level production commerce design. It omits private operational configuration and is separate from the experimental multi-agent orchestration system.*

Implemented commercial capabilities include:

- Bilingual product listings, checkout and consumer information.
- Real Stripe Checkout with server-side price, discount and VAT verification.
- Signed webhook handling, duplicate-event protection, persistent order records and unique eight-digit order numbers.
- Separate EU staging and production databases; private, versioned application delivery files.
- One localized purchase confirmation email with a delivery link, pricing, support contact and a PDF containing the receipt, VAT breakdown and accepted terms.
- Protected ZIP and installable PWA delivery, time-limited single-use delivery links and short-lived delivery sessions.
- Purchase recovery without a new charge or order, preserving the original order number.
- Refund accounting and entitlement revocation for subsequent protected access.
- Scheduled processing, retry handling, backup/restore, controlled checkout pause and rollback.
- Local application data and JSON backups; no continuous network connection required for ordinary offline use.
- Provider-managed fixed-amount and percentage promotion codes, product eligibility, redemption limits and expiration without routine code changes or redeployment.
- Standard-to-Pro upgrade credit based on the actual eligible amount paid, with duplicate-credit prevention and independent retained Standard access.
- Dedicated email-verification upgrade route, separated from ordinary download recovery.
- Permanent, independently provisioned owner access without creating sales, invoices or accounting entries.
- Reusable commercial release architecture shared across product editions.

Revoking an entitlement prevents future protected downloads when applicable. It does not erase previously delivered offline application copies or locally stored customer records.

### Verification evidence

| Verification stage | Recorded result |
|---|---|
| Initial commerce regressions, December 23 | 46/46 passed |
| Standard and Pro release preparation | Standard 22/22; Pro inherited 22/22, additional workflows 11/11, reference calculations 8/8 |
| Website regressions | 10/10 passed |
| Isolated production infrastructure | 52/52 HTTPS restrictions; 21/21 private Standard file checksums |
| Production database migrations and restoration | 4/4 migrations at initial deployment; backup and restore passed |
| Sandbox rehearsal | Genuine provider-side EUR 12.90 and EUR 1.00 Sandbox transactions, signed events, five email deliveries, recovery, full and partial refunds |
| Commerce suite at rehearsal | 65/65 passed |
| Confirmation email and PDF revision | 63/63 commerce regressions; concurrent order numbering and PDF checks passed |
| Production confirmation update | 22/22 security checks; 15/15 targeted regressions |
| Revised private discount checkout | 5/5 targeted tests, including concurrent redemption attempts and VAT calculations |
| Production retail and discounted purchase buttons | Verified in Chrome, both languages, without consuming a redemption |
| First real Stripe payment | EUR 1.00 confirmed in Live mode |
| Owner application library | 5/5 focused tests; 14/14 unauthorized hosted requests rejected; deployed owner access and all 20 initial PWA files verified |
| Dashboard campaign management | 19 automated tests; genuine Sandbox fixed and percentage discounts and upgrade credits |
| Checkout redesign | 15/15 focused tests; all six hosted bilingual acceptance views passed; receipts visually inspected |
| Simplified upgrade verification | 8/8 focused tests; hosted mobile and desktop Chrome checks and production smoke checks passed |
| Genuine paid Pro upgrade | EUR 1.00 additional payment and access confirmed by owner; original Standard entitlement retained by design |
| Standard 1.0.2 / Pro 1.0.1 deployment | 43/43 commercial ZIP entries, 44/44 protected PWA files and 28/28 live bilingual website checks passed |

These are recorded results from different versions and verification scopes. Automated provider simulations, genuine Sandbox transactions, actual email-provider tests and live payment evidence are distinct forms of validation; the numbers should not be added together as a single test suite.

The owner also performed physical mobile acceptance and desktop testing. Specific coverage across current iOS versions and browsers is not fully documented here; comprehensive device compatibility is not claimed.

### Initial Commercial Pilot

On December 29, 2026, Routapaja received its first real customer payment for Vehicle Maintenance Log Standard: EUR 1.00 through Stripe Live following a controlled discount.

The first pilot customer began using the commercially released application, with no technical issues or support requests reported during the first day. Subsequent owner reports confirmed successful paid Pro upgrade and access; two initial pilot users were reported. Live payment paths observed by the owner included Mastercard with Apple Pay and Visa with Stripe Link. These observations establish initial payment and delivery evidence, not exhaustive provider or device certification.

In the verified upgrade pricing scenario, the discounted Standard purchase was EUR 1.00, the discounted Pro price was EUR 2.00, and the actual EUR 1.00 paid for Standard was credited against Pro. The remaining upgrade payment was EUR 1.00, for EUR 2.00 total customer expenditure. Both independent product licences remain available after an upgrade, and the same credit cannot be reused.

The first successful paid upgrade used a recovery-based verification flow. Feedback led to a clearer dedicated email-verification route, now deployed. The revised path has passed automated and hosted acceptance tests; confirmation of its live email and credited checkout by an eligible customer remains open.

The initial commercial pilot demonstrates real-world customer use, payment acceptance and delivery. Full-price sales demand, payment reconciliation and bank payout, broader device compatibility and long-term reliability remain subject to further validation.

## Commercial Product Portfolio

### Vehicle Maintenance Log Standard – released

The first paid application is an offline-capable, bilingual vehicle maintenance log distributed through the Routapaja Store.

The commercial listing is Standard 1.0; the deployed application release is version 1.0.2. It includes a metallic silver application icon, installable PWA assets, local data persistence, JSON backup and restore, PDF reporting, a five-vehicle limit and an Other vehicle category. The product is sold as a one-time purchase, not a subscription. Annual mileage estimates and external calendar integration are being prepared for Standard 1.1.0; they are not yet part of the production Standard release.

- [English product page](https://routapaja.com/products/vehicle-maintenance-log-standard/)
- [Finnish product page](https://routapaja.com/fi/products/vehicle-maintenance-log-standard/)

### Vehicle Maintenance Log Pro – stable release, private paid upgrade pilot

Pro extends Standard for broader vehicle, equipment and fleet maintenance workflows, including operating-hour tracking, recurring service schedules, reusable maintenance templates, parts and supplies, fuel calculations, fleet filtering, PDF reports and CSV exports. It supports unlimited vehicles, Other vehicle and Other machinery or equipment categories. Standard backup migration and restoration are supported and tested. Pro additionally supports annual usage estimates, predictive maintenance dates and calendar integration.

Owner testing of the protected Pro candidate identified a recurring maintenance validation defect and excessive report length. RC3 corrected the initial target handling for time, distance and operating-hour intervals, with editable suggestions and more specific validation messages. RC4 then compacted the fuel report without dropping records.

| Pro verification | Result |
|---|---|
| RC3 recurring interval / target combinations | All seven combinations with AND and OR passed |
| RC3 template creation and reuse | 14 combinations per language passed |
| RC4 extracted package integrity | 22/22 files matched |
| RC4 regression groups | 22 passed |
| RC4 additional workflows | 11 passed |
| RC4 reference calculations | 8 passed |
| RC4 responsive layout checks | 154 passed |
| PDF pages, 500 fuel entries (Finnish) | 28 → 13 |
| PDF pages, 500 fuel entries (English) | 28 → 13 |
| Report reduction | 53.6%; all 500 records preserved; body text 9.5 pt |

RC4 was a verified local release candidate at that development stage. RC5 subsequently added predictive maintenance, annual kilometres / miles / operating-hour estimates, editable predictions, offline calendar export and approval-based PWA updates. RC6 refined operating-hour target suggestions and field-specific validation. RC7 added prefilled Google Calendar and Outlook events and native ICS sharing where supported.

| Later Pro verification | Recorded result |
|---|---|
| RC5 focused automated and browser tests | 23/23 passed; 23 ZIP entries matched |
| RC5 upgrade payment rehearsal | Genuine Stripe Sandbox Standard EUR 1.00 purchase and EUR 1.00 credited Pro upgrade |
| RC6 focused Chrome tests | 12/12 passed; target suggestions, validation and retained data |
| RC7 focused calendar, offline and update tests | 9/9 passed; 24 ZIP contents verified |
| Legacy and recent staging upgrades | RC2 to RC6 and RC6 to RC7 verified in Chrome; existing backup data preserved |
| Stable Pro 1.0.0 | 8/8 focused tests, 24 ZIP contents and 48 Worker modules verified |
| Production Pro 1.0.1 | Protected patch deployed with refreshed gold assets, additional categories and preserved existing records |

Owner acceptance confirmed Google Calendar and Outlook event creation, with a Google Calendar notification synchronized to the owner's phone. Apple Calendar import and native mobile sharing remain subject to physical-device verification. Calendar export creates the next applicable event, not an indefinite series of future maintenance events. Provider-specific confirmation and reminder settings remain under user control.

The stable Pro 1.0.0 release was deployed for private paid upgrades and owner access, followed by patch 1.0.1. The public bilingual catalogue lists Pro at EUR 59.90 including VAT; general retail checkout remains disabled. The paid upgrade pilot has demonstrated actual payment and Pro access.

- [English product page](https://routapaja.com/products/vehicle-maintenance-log-pro/)
- [Finnish product page](https://routapaja.com/fi/products/vehicle-maintenance-log-pro/)

### Owner access and reusable product delivery

A permanent private owner entitlement and authenticated application library are now implemented and deployed. They are independent of commercial orders, payment records and accounting entries. Owner provisioning is integrated into the future commercial release workflow.

Standard and Pro are available through the owner's private application library, with protected ZIP and PWA delivery. The owner confirmed PC access, mobile installation and offline reopening. The Windows application library has also been synchronized with the released product packages. Unauthorized access and reuse of one-time login codes were rejected in production verification.

The entitlement model preserves separate Standard and Pro licences following a customer upgrade. Customers can continue using Standard alongside Pro and recover either entitled application. The original amount paid can be credited against an eligible Pro upgrade only once.

Future products can reuse the existing checkout, webhook, receipt, promotion, entitlement and delivery architecture rather than recreate the complete launch process.

## Reusable Product Architecture and Design

The initial vehicle maintenance product family has established a repeatable visual and technical release model for subsequent products.

### Shared visual identity

| Edition | Approved treatment | Status |
|---|---|---|
| Free | Flat white symbols, dark background, blue checkmark, no outer border | Master assets prepared; no Free vehicle application published |
| Standard | Polished metallic silver, dark blue background, identical blue checkmark | Deployed in Standard 1.0.2 and public product assets |
| Pro | Polished gold, dark blue background, identical blue checkmark | Deployed in Pro 1.0.1 and public product assets |

A single approved high-resolution gold artwork master is the geometry source for all three variants. Deterministic image processing preserves the composition and blue checkmark while applying edition-specific material and border treatments. Exported assets include PNG icons, favicons, Windows ICO, Apple Touch and PWA / maskable icons.

Two independent export runs produced identical checksums. The recorded visual comparison checked 59,052 checkmark-region pixel values without differences; all 58 collection files and archive entries were verified. Physical launcher icon refresh on already-installed mobile applications remains unverified.

This establishes a reusable product-family design process rather than manually recreating assets for each platform and edition.

### Reusable product infrastructure

The same commercial foundation supports multiple independently licensed products: bilingual product pages, server-side price and promotion validation, signed payment events, receipt generation, recovery, protected application installation, and owner entitlement provisioning.

The offline-first applications retain customer records on the device and provide JSON backup and restoration rather than mandatory cloud synchronization. Package changes are versioned, and existing records are tested against updates. This reduces repeated release engineering and unnecessary service dependencies while preserving a clear separation between local application data and commercial transaction records.

## Current Application Update Development

The following improvements have been prepared locally; they have not been packaged or deployed to production as of December 30, 2026.

### Shared update policy

- Check for newer versions on an online application launch, with a persistent rolling 24-hour cooldown after successful checks.
- Retry failed checks on a later launch; no scheduled background polling or manual check button.
- Notify the user only when a newer version is available and require explicit installation approval.
- Preserve existing records and create a recoverable backup before installation.
- Expose only current version information through public discovery, so an expired delivery session does not block notification of a Standard update.
- Keep application packages protected by entitlement verification; renew access when necessary. Ordinary offline use remains available.

Eight focused Chrome scenarios per edition passed, covering cooldown, offline behavior, failed checks, concurrency, user approval and backup protection. Three additional focused test groups verified expired-session discovery, protected downloads and the shared policy in the local Worker environment.

### Standard 1.1.0 local preview

The prepared candidate adds optional annual mileage estimates in kilometres or miles, predictive maintenance dates, editable estimates, Google Calendar and Outlook event drafts, offline ICS export and native sharing where supported. Notifications are configurable from zero to 365 days, with a seven-day default.

Three automated Chrome test groups passed in the documented development run. The owner subsequently confirmed that the calendar workflow and JSON backup restoration work smoothly in the local preview. However, manual acceptance identified a remaining recurring-maintenance validation defect. It must be corrected and retested before release; previous passing automated tests do not establish that the affected user workflow is correct.

Actual Apple Calendar compatibility and physical native-sharing behavior remain unverified. Standard 1.0.2 and Pro 1.0.1 remain the deployed versions.

## Credential Management and Recovery

A centralized encrypted credential vault was created for the commercial and development environments. It uses AES-256-GCM authenticated encryption and restricted local access permissions.

Recorded recovery verification included restoration outside the original Windows user-profile encryption context through an isolated process, rejection of tampered encrypted data, comparison with an independent encrypted production backup and successful offline-backup restoration. Existing credentials and provider configurations were preserved.

This is a demonstrated improvement in credential organization and recoverability, not a claim of comprehensive security certification. Legacy credential-copy hygiene, reconciliation of remaining staging records and recovery on a separate physical computer remain further work.

No private file paths, access codes, keys, recovery passphrases or detailed credential mappings are published here.

## Automated Research

Controlled commercial research trials successfully
demonstrated public web data retrieval, persistent source
storage and transfer of research findings between agents
using a local AI model.

Web research currently supports keyword-based GitHub
repository searches, Crossref publication searches and
access to explicitly approved public web sources.

Research findings are classified to distinguish verified
observations, observed prices, indirect demand signals,
verified sales figures, model estimates and unverified
assumptions.

Source references are checked during research processing
and inter-agent result transfer.

Research coverage remains limited. The current system
cannot independently establish market demand or willingness
to pay across arbitrary commercial sectors.

## AI-Driven Executive Coordination

The original conceptual organization consisted of specialized technical, commercial, operational, financial, opportunity, growth and builder roles, together with an independent Red Team.

A dedicated AI-driven CEO coordination role was introduced
during subsequent infrastructure development to support
the transition from manually coordinated agent workflows
towards autonomous organizational decision-making.

A local AI-driven CEO coordinator has been implemented
alongside the existing rule-based coordination mechanism.

The AI coordinator can generate structured task proposals,
select agents, establish priorities, delegate research and
artifact creation, and evaluate previous task outcomes.

Task proposals are programmatically validated before
admission to the persistent task queue.

The initial live AI coordination trial demonstrated
technical feasibility but insufficient decision reliability.

During that trial, one of six proposed tasks was accepted.
No digital artifact was completed fully autonomously.

Subsequent improvements reduced the fixed CEO instruction
context from 25,469 to 5,174 characters and introduced
more explicit action options, rejection feedback,
error classification and persistent model invocation limits.

A subsequent development cycle included an unsuccessful
initial run and a separate verification run following
an implementation correction.

Across these runs, four of seven proposed actions were
accepted. Of four proposed executable agent tasks,
three were accepted.

Two agent tasks completed without manually initiated retries.

The AI coordinator independently continued an alternative
commercial project after a research task failed, delegated
digital artifact creation and initiated subsequent financial
evaluation based on successful structural validation.

The resulting Watercolour Swatch Journal Worksheet prototype
passed all five automated structural checks.

Its print layout, commercial suitability and market demand
have not yet been validated.

A further development cycle (Phase 19.2) improved the
classification of research evidence and assumptions, CEO
error feedback and bounded corrective planning, structural
validation of owner approval requests, and independent
project continuation.

Three separate experiments were conducted using the locally
hosted qwen35-64k model through Ollama.

| Live model experiment metric | Result |
|---|---|
| Planning rounds | 7 |
| Proposed actions | 11 |
| Accepted actions | 6 (54.5%) |
| Unaccepted actions | 5 |
| Independently completed tasks | 5 |
| Automatic task retries | 0 |
| Corrected plans | 1 |
| Automatic artifact corrections | 1 |
| Validated final artifacts | 1 |
| Local model calls | 12 |
| Total execution time | 228.7 seconds |

The local AI coordinator delegated the creation of a printable
household food waste tracking worksheet. An intentionally
introduced heading error was detected during validation.
The CEO delegated a corrective task, and the corrected
artifact passed all five automated structural checks.

STOP–START recovery was also demonstrated. No tasks were
manually retried during the experiments, although software
corrections and development interventions were required
between separate runs.

The watercolor swatch journal remained in the evaluation
stage. Reliable autonomous progression of multiple independent
projects has not yet been established.

Automatic retries have been validated using synthetic model
responses but were not exercised in the Phase 19.2 live
experiments. CEO-directed artifact correction and revalidation
have now been demonstrated with a live local model.

Commercial reasoning remains susceptible to unsupported claims.
Owner approval requests can satisfy structural requirements
without offering meaningfully distinct alternatives. The latest
project suspension and recovery safeguards were validated
synthetically and require further live verification.

Artifact usability, print layout and market demand remain
unverified. Uninterrupted autonomous operation without
intermediate implementation changes, consistent commercial
reasoning and long-duration autonomy require further validation.

## Infrastructure Resilience and Backup Development

The original infrastructure design consists of two primary
computational nodes:

- A low-power coordination and automation node
- A higher-performance software development and computation node

An additional existing desktop computer has been identified
as a potential dedicated backup node.
Its initial intended purpose is to improve operational
resilience through physically separate, versioned backups
without requiring additional hardware investment.

Potential future responsibilities include:

- Source code and Git repository backups
- Database backups
- Agent configuration backups
- Development log preservation
- Digital product and prototype preservation
- Backup restoration and recovery testing
- Additional computational workloads where economically justified

The additional node has not yet been deployed.
Its hardware condition, available storage capacity,
operating system configuration and network integration
require verification.

Automated cross-device backup workflows for the broader orchestration infrastructure and independent recovery on another physical machine remain future development objectives. Separately, the commercial credential vault and offline backup restoration were verified in December 2026.

The original two-node architecture remains the primary
operational design. The additional backup node represents
a potential infrastructure extension using existing hardware.

## Recovery and Operational Boundaries

Source code restoration was previously verified, with all
24 tests available at that development stage passing in
the restored environment.

The current browser runtime implementation is restricted
to reviewed software templates and permitted modifications.

It does not provide virtual-machine-level isolation and
must not be used to execute arbitrary untrusted code.

The separate Hermes development experiments also do not
establish general-purpose secure workload isolation.

Project directories, agent instructions and disabled tool
configurations should not be treated as equivalent to
operating-system-level or virtual-machine-level security
boundaries.

A supervised internal prototype pilot remains the recommended next validation step for the primary orchestration system. That research system is not yet considered ready for continuous autonomous production operation or an independently executed commercial pilot.

The primary agent task queue was last independently verified in STOP mode following the Phase 19.2 experiments. Database and STOP-state integrity were verified at that development stage. No money was spent, products published or customers contacted during those experiments.

The subsequent standalone Hermes experiments and supervised product launches do not establish additional production orchestration capabilities or changes to the primary task queue.

Commercial payment acceptance, protected delivery, owner access and paid product upgrades have now been demonstrated through the separate supervised business workflow, beginning with the first live pilot payment on December 29. No revenue has been attributed to the autonomous orchestration experiments themselves.

Uninterrupted autonomous production deployment, reliable commercial reasoning, long-duration operation, independently verified market demand and financial sustainability remain distinct evaluation objectives.

## Confidentiality & Public Documentation

This repository is a public architecture and
project case study.

The following materials are intentionally excluded:

- Proprietary source code
- Complete agent system instructions
- Detailed commercial strategies
- Unpublished product concepts and proprietary opportunity research
- Financial thresholds
- Authentication credentials
- Internal project data
- Detailed infrastructure configurations
- Private operational documentation
- Proprietary implementation mechanisms

Published architecture diagrams represent general design principles, intended research-system behavior or explicitly identified commercial production flows. They are not detailed network or security configuration maps.

The objective of this repository is to demonstrate
architectural thinking, AI governance, business
understanding and system design without disclosing
commercially sensitive implementation details.

## Competencies Demonstrated

- Multi-agent architecture design
- AI workflow orchestration
- Controlled autonomous systems
- AI governance and human oversight
- Risk management
- Authorization architecture
- Business process automation
- Financial governance
- Hybrid infrastructure planning
- Computational resource optimization
- Local and cloud AI architecture
- Platform independence
- Requirements engineering
- Strategic business development
- AI-assisted software development
- Persistent project state design
- Modular system architecture
- Continuous improvement
- Resource-efficient technology planning
- Security-conscious system design
- Founder-led product development and commercial release management
- Progressive web application design and offline-first data handling
- Bilingual product delivery and responsive interface validation
- Serverless application architecture and isolated environments
- Stripe Checkout and event-driven payment integration
- Idempotent event processing, entitlement management and payment recovery
- VAT-aware transaction records and durable customer documentation
- Transactional email authentication and PDF generation
- Regression testing, browser automation and release integrity verification
- Independent acceptance testing of AI-generated software
- Encrypted credential lifecycle management and backup restoration
- Provider-managed promotional pricing and server-side eligibility validation
- Customer upgrade credits, independent product entitlements and protected owner provisioning
- Privacy-conscious offline-first product lifecycle and data migration
- Calendar interoperability and predictive maintenance scheduling
- Deterministic product asset generation and cross-platform application icon standardization
- Incremental release management, staged rollout and backward-compatible updates
- Evidence-based distinction between prototype, staging, production and commercial validation

## Related Projects

- [Personal technical portfolio](https://juusokalvia.github.io/)
- [AI-Powered Business Intelligence & Research System](https://github.com/JuusoKalvia/ai-business-intelligence)
- [Automated Business Data Collection & Intelligent Lead Generation](https://github.com/JuusoKalvia/automated-business-data-collection)

---

**Author / Founder:** Juuso Kälviä

**Business:** Routapaja — registered Finnish sole proprietorship

**Repository type:** Public architecture, research and commercial implementation case study

**Status:** Operating digital business; Standard commercial sales enabled; Pro private paid upgrade pilot; active product development; experimental autonomous orchestration

**Focus:** Autonomous Systems, Artificial Intelligence, Automation, System Architecture, Software Engineering & Digital Business Development

**Last updated:** December 30, 2026

