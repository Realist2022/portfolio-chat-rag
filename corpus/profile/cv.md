# Sonny Tapara: CV

AI Systems Builder and Full-Stack Engineer. This is Sonny's master CV: everything from
his tailored CVs, LinkedIn and portfolio site in one place, split into sections so each
part can be found on its own. A CV he sends for a particular job is a shorter cut of
this one. Contact details are left out on purpose: visitors get in touch through the
website.

## Profile

AI Systems Builder and Full-Stack Engineer, based in Auckland, New Zealand. NZ citizen.
GitHub: github.com/Realist2022.

Designs and deploys reliable, production-oriented AI systems and SaaS applications that
automate workflows and solve real-world problems. Experienced in architecting
retrieval-augmented generation (RAG) pipelines, domain-specific small language model
(SLM) fine-tuning, deterministic guardrails, and scalable cloud media and data
workflows. Combines full-stack software engineering (Python, FastAPI, Node.js, React,
AWS/GCP) with a ground-up systems mindset rooted in hardware diagnostics and physical
infrastructure.

## Skills

- AI and LLM systems: RAG pipelines, hybrid search (vector + BM25), LLM evaluation and
  LLM-as-a-judge, AWS Bedrock Guardrails, SLM fine-tuning (LoRA/QLoRA, Unsloth), vLLM,
  Ollama, prompt engineering, Microsoft Presidio (PII redaction), Instructor/Pydantic,
  Google AI Studio, Gemini AI, Claude / Anthropic API, Azure Custom Vision.
- Backend and data: Python, FastAPI, Node.js, Express.js, RESTful APIs, ETL data
  pipelines, BigQuery, MongoDB, MySQL, SQL Server, Power BI.
- Cloud and DevOps: AWS (Lambda, Bedrock, S3, Cognito), Google Cloud Platform (Cloud
  Storage, BigQuery), Terraform, Docker, Kubernetes (kubectl, minikube), CI/CD (GitHub
  Actions, OIDC, Bamboo), Firebase, Git/GitHub.
- Frontend and mobile: React.js, React Native (Expo), Next.js, JavaScript (ES6+),
  TypeScript, HTML5/CSS3, Tailwind CSS, Bootstrap, responsive UI, Power BI.
- More AI tooling: vector databases (Qdrant), context engineering, OpenAI API, CrewAI
  agents, Langfuse tracing, Hugging Face, LLM structured output (JSON schema).
- More backend and cloud: authentication (Firebase Auth, AWS Cognito), Firestore,
  DynamoDB, AWS API Gateway, CloudFront, AWS CDK, Google Cloud Run, Secret Manager,
  Modal (serverless GPUs), Google Maps API, YAML, Vercel.
- Tools and ways of working: VS Code, Cursor, Claude Code, Firebase Studio, Agile, Jira,
  Trello.
- Soft skills: problem solving, collaboration, adaptability, communication.

## Full skills inventory

Every skill Sonny has used across his work, study and projects since 2016, grouped by
area. Where a skill comes from a project, the project is named.

- AI engineering: retrieval-augmented generation (RAG), hybrid search (dense vectors
  plus BM25), document chunking and embedding pipelines (OpenAI embeddings, with a
  cache), vector databases (Qdrant), reranking by authority, retrieval evaluation
  (hit@1, MRR), LLM-as-a-judge evaluation, evaluation gates with no-regression
  baselines, guardrails (AWS Bedrock Guardrails), prompt and context engineering,
  structured output (Instructor, Pydantic, JSON schema), multi-agent pipelines, model
  fallback, PII redaction (Microsoft Presidio, spaCy NER), human-in-the-loop review.
- Model fine-tuning and serving: SLM fine-tuning with LoRA and QLoRA (Unsloth, TRL,
  PEFT, Hugging Face Transformers and Datasets), synthetic training-data generation
  (from the ESCO taxonomy), precision/recall/F1 evaluation, GGUF export and Ollama
  Modelfiles, vLLM serving with LoRA adapters, Modal serverless GPUs, Weights & Biases.
- AI platforms and models: OpenAI API, Anthropic Claude API, Google Gemini, Google AI
  Studio, AWS Bedrock, Llama 3.2, Azure Custom Vision (image classification, dataset
  preparation, training and evaluation), CrewAI, Langfuse.
- Languages: Python, JavaScript (ES6+), TypeScript, SQL, HTML5, CSS3, YAML, Bash,
  MicroPython.
- Backend: FastAPI, Node.js, Express.js, REST API design and integration, server-sent
  events (streaming), authentication (Firebase Auth, AWS Cognito, bearer API keys),
  file uploads (Multer), pagination and error handling, ETL pipelines.
- Frontend: React, Next.js, Tailwind CSS, Bootstrap, responsive UI, Google Maps API.
- Mobile: React Native, Expo, cross-platform apps (Growise, a goals app, a dice game,
  the first Snap & Share).
- Data: BigQuery, Google Cloud Storage, MongoDB (Atlas), MySQL, SQL Server, Firestore,
  DynamoDB, Power BI dashboards, schema transformations.
- Cloud, AWS: Lambda, API Gateway, S3, CloudFront, Cognito, DynamoDB, Bedrock, AWS CDK.
- Cloud, Google: Cloud Run, Cloud Storage, BigQuery, Secret Manager, Artifact Registry,
  Workload Identity Federation, Firebase.
- Cloud, other: Microsoft Azure, Vercel, Modal, Qdrant Cloud, Hugging Face Hub.
- DevOps: Docker, Docker Compose, Kubernetes (kubectl, minikube), Terraform, CI/CD with
  GitHub Actions (OIDC) and Atlassian Bamboo, SonarQube, Cortex.io, Git and GitHub,
  uv, pytest, Ruff.
- Tools: VS Code, Cursor, Claude Code, Firebase Studio, Jira, Trello.
- Ways of working: Agile, team projects at Mission Ready, writing technical
  documentation and handovers, customer discovery (finding pain points to set scope).
- Hardware and electronics: component-level fault finding, microsoldering, hot air
  rework, multimeters and microscopes, console repairs and mods, ESP32
  microcontrollers, sensors, home automation (Home Assistant), rooftop solar, laser
  cutting and engraving.
- Applied ML and LLM engineering (hands-on in projects, still building depth):
  working with LLMs and foundation models (Claude and OpenAI models in the two RAG
  assistants; Llama 3.2 3B in the Guestimator); PyTorch and Hugging Face Transformers,
  used through the Unsloth/TRL fine-tuning of the Guestimator model; designing
  quantitative evaluation benchmarks (the 163-question evaluation gate with an LLM
  judge and MRR, the chatbot's retrieval eval, the Guestimator's F1 and pass/fail
  harness); diagnosing failure modes in production AI systems (tracing the Guestimator
  model's repetition loop to its max-token cut-off, adding the Gemini fallback, and
  finding where long requirements and job-specific relevance made the model under-score);
  and production software and ML engineering (shipping these models behind FastAPI
  with CI, tests, secrets and cloud deploys).
- Earlier trade skills: Hiab crane operation, heavy truck driving, load and lift
  planning, safety compliance.
- Soft skills: problem solving, root-cause thinking, collaboration, adaptability,
  communication, customer service, working under pressure.

## Experience: AI Systems Engineer at Seen Ventures

Seen Ventures, 7 September 2026 – 20 November 2026 (10 weeks). Role: AI Systems Engineer.

- Architected and built a proof-of-concept RAG assistant for members of a New Zealand
  carbon certification body (client not named here), to navigate certification
  schemes, ISO 14064-1 definitions and pre-audit readiness, with cited answers from
  official documentation.
- Designed a hybrid retrieval pipeline combining vector embeddings and BM25 with
  authority ranking and document aliases, to prioritise official rules and improve
  search recall.
- Enforced ISO 14065 independence and impartiality by layering AWS Bedrock Guardrails
  with strict prompt rules, systematically testing against both over-blocking and
  under-blocking.
- Engineered an automated evaluation gate of 163 test questions using an LLM judge,
  Mean Reciprocal Rank (MRR) retrieval metrics and a no-regression baseline, required
  before any prompt, document or FAQ change goes live.
- Delivered a human-in-the-loop admin portal for non-technical staff to audit member
  chats and approve answer corrections, with a full audit trail.
- Deployed serverless infrastructure on AWS (Lambda, S3, Cognito) via Terraform and
  GitHub Actions (OIDC), with Python/FastAPI, Next.js and Claude, at an operating cost
  of about US$1.50 a day per 1,000 queries, and handed over complete technical
  documentation.

## Experience: Software Engineer (Data & Integrations) at Foodstuffs

Foodstuffs, July 2025 – October 2025. Role: Software Engineer (Data & Integrations).

- Engineered scalable REST API integrations and containerised ETL data pipelines
  (Node.js, Docker, Kubernetes) to extract, transform and ingest enterprise engineering
  metrics into Google Cloud Storage and BigQuery.
- Automated real-time code health and CI/CD telemetry across SonarQube, Cortex.io
  (scorecards/EDP) and Bamboo build pipelines, with resilient pagination and error
  handling, powering Power BI dashboards.
- SonarQube: automated extraction of code-quality metrics through the SonarQube REST
  API, giving teams real-time insight into code health.
- Cortex.io: ingested and extracted data for engineering scorecards and the EDP.
- Bamboo: metrics on failed CI/CD builds, with pagination and error handling.
- Engineered a data pipeline for large-scale ingestion into Google Cloud Storage, and
  schema transformations in BigQuery that delivered clean, optimised datasets for
  Power BI reporting.

## Experience: Hiab Operator and Heavy Truck Driver at Crane and Cartage

Crane and Cartage, September 2021 – November 2024. Role: Hiab operator and heavy truck
driver.

Executed high-precision crane lifts and heavy transport logistics in high-pressure
environments, requiring strict safety compliance, spatial planning and real-time
operational coordination.

## Experience: Electronics Repair Technician

Workshop / self-employed, July 2016 – September 2021. Role: Electronics Repair Technician.

- Diagnosed and repaired complex motherboard- and circuit-level faults across gaming
  consoles and consumer electronics, using microsoldering, hot air rework and
  multimeter diagnostics.
- Applied systematic root-cause troubleshooting and hardware modification skills
  (cooling, storage and custom board repairs) while maintaining reliable turnaround for
  a growing client base.
- Typical jobs: HDMI and USB-C port replacements, power and overheating faults,
  controller stick-drift repairs, SSD and cooling upgrades, and LED mods for PlayStation
  and Xbox consoles, using hot air rework stations, multimeters, microscopes and
  microsoldering equipment.
- Customer service: reliable turnaround and personal service for a growing client base.

## Key project: CV to Job Guestimator, a self-hosted multi-agent SLM pipeline

Stack: Llama-3.2-3B, Unsloth, vLLM, FastAPI, Modal.

- Fine-tuned a Llama-3.2-3B model using Unsloth (4-bit QLoRA, LoRA rank 16) on a
  synthetic dataset generated from the ESCO skills and occupations taxonomy, reaching a
  95.8% F1 score on technical skill extraction on the held-out ESCO-based test set.
- Serves the same fine-tune two ways: as a LoRA adapter on vLLM (Modal, L4-class GPU)
  and as a quantised GGUF on Ollama for local or on-premises use.
- Replaced per-token external API dependencies by running three structured-extraction
  agents on a single self-hosted model served via FastAPI on Modal (L4 GPU).
- Implemented decoupled PII sanitisation boundaries using Microsoft Presidio (NER and
  regex) alongside a deterministic 60/40 weighted scoring engine to evaluate CVs
  against job requirements.
- Falls back to Gemini automatically if the small model errors, times out or loops, and
  records which model scored each run. A task harness with pass/fail thresholds and
  run artifacts makes every model or prompt change measurable.
- Live on Sonny's portfolio: visitors drop in a job listing and it scores Sonny's own,
  pre-redacted CV against it (FastAPI on Google Cloud Run, model on Modal).

## Key project: RAG chatbot on Sonny's portfolio

Stack: Python, FastAPI, Qdrant Cloud, OpenAI embeddings, Google Cloud Run, Terraform,
GitHub Actions.

- A live chatbot on the portfolio site that answers questions about Sonny's work with
  cited sources, built over a markdown corpus of his CV, projects and READMEs.
- Hybrid search (dense vectors plus sparse BM25) in Qdrant, with a retrieval evaluation
  (hit@1, MRR) that has to pass before a new index is promoted.
- Streams replies over server-sent events; deployed on Google Cloud Run with
  infrastructure in Terraform and automatic deploys from GitHub Actions via Workload
  Identity Federation.

## Key project: My SnapShare, a live event photo and video sharing SaaS

My SnapShare (mysnapshare.com), a live SaaS product Sonny co-founded and built.

- A commercial web application that lets event hosts collect original-quality guest
  photos and videos through instant QR code links, with no app download needed.
- Engineered a high-throughput media ingestion and gallery delivery workflow supporting
  tiered event capacities (up to 15,000 photos and videos and 500 MB video uploads per
  event), live gallery streaming and one-click bulk archive downloads.
- Implemented end-to-end SaaS product infrastructure: self-serve free-trial onboarding,
  tiered NZD one-off event billing with upgrade difference calculation, custom guest
  themes and automated gallery lifecycle retention (12–24 months).
- Current stack: Next.js and TypeScript (Tailwind CSS) on Vercel, with a Python FastAPI
  backend on AWS Lambda behind API Gateway, using Cognito, DynamoDB, S3 and CloudFront,
  all defined in AWS CDK.
- The first version (Snap & Share, February 2026) was built on Firebase: a QR code and
  deep-link join flow so guests join an album instantly with no account; a dual-role
  Firebase Auth setup (anonymous sessions for guests saved on the device, email and
  password accounts for hosts) that restores role and active album across app launches;
  Firestore with a shared photos collection keyed by album; and real-time onSnapshot
  listeners so hosts see uploads arrive live from many guests during an event.

## Key project: Growise, an AI mobile gardening assistant

Stack: React Native, Firebase, Google Gemini AI.

Developed a cross-platform mobile application integrating Google Gemini AI and Firebase
to generate localised planting schedules for crops such as potatoes and kūmara.

## Key project: AI car insurance chatbot and vehicle image classifier

May 2025 and April 2025.

- Built a contextual policy-scanning chatbot for Turners' car insurance policies, using
  Google AI Studio and multi-step prompt engineering to accurately answer customer
  insurance enquiries from live policy URLs. Started by identifying key customer pain
  points to set the chatbot's scope and requirements.
- Trained a real-time vehicle classification and write-off assessment model with Azure
  Custom Vision, integrated into a React/Express web workflow with Multer file handling
  to reduce manual claims review.

## Other projects

- AI interview-prep chatbot: rehearse answers and get instant feedback (React, Node.js,
  Express, Google AI Studio).
- Z App station locator: React and Google Maps frontend with Node.js/Express APIs and
  MongoDB Atlas, with interactive mapping and real-time search, built in a team using
  an Agile workflow.
- Earlier web and app projects at Mission Ready and on GitHub: an AI chatbot
  boilerplate (React, TypeScript, Tailwind CSS, with a Node.js backend), a Trade Me
  style auction prototype and API, a business association website, a React Native goals
  app and dice game, and several HTML/CSS sites including a touch rugby page.
- Document ingestion and embedding tools: a Python pipeline that chunks documents and
  embeds them with OpenAI embeddings (with a cache) before loading a vector database.
- Home and maker projects: an automated aquaponics system with sensor monitoring
  (ESP32/MicroPython), greenhouse gardening, a rooftop solar install, home automation
  with Home Assistant, and laser-cut and engraved home decor.

## Education: Mission Ready HQ

New Zealand Diploma in Web Development and Design (Level 5) and Certificate in Applied
Digital Technology Product Solutions (Level 6 micro-credential), Mission Ready HQ,
Nov 2024 – Nov 2025.

Completed an accelerated full-stack software engineering programme incorporating NZQA
Levels 3–6 and specialised micro-credentials in AI development.

## Interests

Gym (natural bodybuilding), touch rugby (played at the New Zealand Nationals), gardening
(aquaponics, hydroponics, an automated greenhouse), home automation, low-and-slow
charcoal BBQ, kayak fishing and microcontrollers.

References available on request.
