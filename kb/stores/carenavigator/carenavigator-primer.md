# CareNavigator Primer

CareNavigator is a private NestJS/TypeScript backend for an AI health education platform. Its purpose is not to diagnose, prescribe, or replace clinicians. It is built around a narrower and safer job: help patients, caregivers, seniors, and health-conscious consumers learn how to use general AI tools for health questions with structure, context, and guardrails.

The product idea is captured in the repo's business and knowledge-base documents as "consumer AI health education": teaching people how to use tools like ChatGPT and Claude for health tasks such as understanding lab results, preparing better questions for a doctor visit, building a health profile, navigating insurance appeals, or learning how to evaluate AI output. The code implements the early backend shape for that idea: content management, a searchable knowledge base, an assistant that retrieves curated content, community workflows, commerce tiers, and premium service requests.

## The Problem It Addresses

Consumers are already asking AI systems health questions, but the repo frames a clear gap: powerful AI health tools are arriving faster than consumer education. A newly diagnosed patient or family caregiver may have urgent questions, low medical confidence, and little understanding of what AI can safely do. Without structure, they can over-trust an answer, share sensitive data carelessly, or mistake educational output for medical advice.

CareNavigator's answer is to become the "driving school" for AI-powered health tools. It teaches the skill of using AI safely in health contexts, rather than claiming to be the clinical tool itself.

## What The Platform Does

At the product level, CareNavigator is organized around four user-facing surfaces:

1. Practical educational content: articles, workflow guides, case studies, video transcripts, and prompt templates grouped into health navigation tracks.
2. A curated knowledge base: content is embedded into a vector index and searched semantically, with lexical BM25 search and optional reranking layered in.
3. An AI assistant: user messages are safety-checked, then answered from retrieved CareNavigator content, with suggested resources and an educational disclaimer.
4. Community and premium workflows: interest groups, live sessions, curated Q&A, tiered products, Clarity Reports, trial matching, navigation sessions, and review-before-delivery service lifecycles.

The documents describe twelve content domains: AI literacy, health profiles, lab results, medical records, cancer navigation, chronic disease, mental health, senior health, insurance appeals, clinical trials, decision-making, and caregiver workflows. The source code mirrors those domains as typed value objects and DTO validation constraints.

## Key Concepts

### Consumer AI Health Education

This is the repo's core category. CareNavigator does not primarily teach medicine; it teaches non-clinicians how to use AI tools to understand and organize health information, ask better questions, and advocate for themselves.

### Content Tracks

Content is typed by track, tier, audience, conditions, topics, and author. Tracks include cancer navigation, lab results, clinical trials, caregiver workflows, health-profile setup, insurance appeals, medical records, mental health, chronic disease, decision-making, senior health, and AI literacy.

### Tiered Access

The domain model uses access tiers: free, entry, community, and premium. Commerce products map purchases to those tiers, and assistant retrieval can filter by the user's tier.

### Living Knowledge Base

Published content becomes searchable knowledge. The backend listens for content lifecycle events, embeds published or updated content, stores vector entries, maintains a BM25 index, and removes archived content from active search.

### Retrieval-Augmented Assistant

The assistant is retrieval-augmented: it searches the knowledge base for relevant entries, injects the matching text as context, generates an educational response from that context, and returns suggested content references. The implementation is currently deterministic and template-like rather than a live LLM call, but the architecture is ready for an LLM-backed response generator.

### Safety Boundary

The safety service blocks messages that ask for diagnosis, prescriptions, medication recommendations, or treatment plans. All assistant responses append a disclaimer that the information is educational and not medical advice.

### Community Flywheel

The product documents describe a compounding loop: content attracts users, community questions and live Q&A create new reviewed insights, those insights enrich the knowledge base, and the assistant becomes more useful.

### Premium Review Workflow

Premium requests can generate draft Clarity Reports, trial matches, and specialist recommendations. The service lifecycle requires processing, submission for review, approval by a reviewer, and only then delivery. This matters because the repo's healthcare boundary depends on reviewed educational navigation, not unreviewed clinical directives.

## How The Code Is Built

The runnable application is a NestJS API.

- `src/main.ts` creates the Nest app, installs a global validation pipe, and publishes Swagger docs at `/api`.
- `src/app.module.ts` composes seven modules: shared, content, knowledge base, assistant, community, commerce, and premium.
- `src/shared` contains domain events, value objects, and the in-process event bus.
- `src/modules/content` manages content items and prompt templates. Publishing, updating, and archiving content emits domain events.
- `src/modules/knowledge-base` handles embeddings, vector storage, BM25 indexing, reciprocal-rank fusion, optional reranking, tier/audience boosts, query logging, and search endpoints.
- `src/modules/assistant` manages conversations, safety validation, retrieval from the knowledge base, response generation, suggested content, and disclaimers.
- `src/modules/community` manages members, interest groups, live sessions, discussions, and curated Q&A.
- `src/modules/commerce` manages customers, products, tier changes, purchases, and access checks.
- `src/modules/premium` manages service requests, Clarity Report generation, review, approval, delivery, SLA status, trial matches, specialists, and navigation sessions.
- `scripts/` contains the repo's knowledge-base ingestion support: source loading, semantic chunking, embedding utilities, BM25/vector data generation, context ingestion, and exported KB trees.

The backend is mostly in-memory at this stage. Repositories and vector stores provide useful domain behavior and tests, but production persistence and external service integrations are not the main maturity point of this checkout.

## The Runtime Flow

For a content-to-answer path:

1. A content item is created and published through `ContentService`.
2. Publishing emits a `ContentPublished` domain event.
3. `KnowledgeBaseService` subscribes to that event, embeds the content text, creates a `VectorEntry`, inserts it into the vector store, and adds the text to the BM25 index.
4. A user starts a conversation through `AssistantController`.
5. When the user sends a message, `SafetyService` rejects unsafe clinical requests before retrieval.
6. Safe questions are searched against the knowledge base with the conversation tier as a filter.
7. The assistant builds a response from retrieved content, attaches suggested content refs, and appends the educational disclaimer.

For a premium-report path:

1. A customer creates a premium service request with intake details.
2. `PremiumService` processes the request through `ReportGeneratorService`.
3. The generated draft includes report sections, trial matches, and specialist recommendations.
4. The request is submitted for review.
5. A reviewer approves or rejects it.
6. Only approved reports can be delivered; delivery emits a `ReportDelivered` event.

## How To Run It Locally

The repo is an npm package named `care-navigator`. The key commands from `package.json` are:

```bash
npm install
npm run start:dev
```

You should expect a NestJS API server, with Swagger documentation mounted at `/api`, usually on port `3000` unless `PORT` is set.

Useful commands:

```bash
npm run build       # nest build
npm run start       # nest start
npm run start:dev   # nest start --watch
npm run start:prod  # node dist/main
npm test            # jest
npm run test:cov    # jest --coverage
npm run lint        # eslint "{src,tests}/**/*.ts" --fix
```

Knowledge-base support commands:

```bash
npm run build-kb-inputs
npm run export-kb-tree
npm run seed:full
```

Note: `seed:full` references `npm run seed`, but the visible `package.json` in this checkout does not define a `seed` script. Treat that as an integration gap in the current repo state.

## What Is Implemented Versus Intended

Implemented in source:

- NestJS API bootstrapping and Swagger documentation.
- Content, prompt-template, community, commerce, assistant, knowledge-base, and premium modules.
- DTO validation with class-validator and class-transformer.
- In-memory domain repositories and vector stores.
- Event-driven content-to-KB indexing.
- Hybrid retrieval pipeline with vector search, BM25, reciprocal-rank fusion, optional rerank, and boosts.
- Safety filtering for diagnosis/prescription/treatment-plan requests.
- Premium report lifecycle with review gates.
- Jest tests covering safety, assistant flow, content-to-search integration, commerce tiers, premium workflows, and report generation.

Described as product or design intent in documents:

- Large-scale consumer education distribution across YouTube, newsletter, community, courses, and premium services.
- The full curated health knowledge base as a business asset.
- Physician-led live Q&A and expert-reviewed community enrichment.
- Broad market positioning and revenue strategy.
- External integrations with payment processors, clinical-trial databases, or real medical reviewer networks.

The most honest reading is: CareNavigator is an early but coherent backend implementation for a clearly defined AI health education business. The source expresses the domain boundaries and the event-driven architecture well; the production surface, persistence, and external integrations are still to be completed.

## Where To Look First

- `README.md`: repo overview and development instructions.
- `docs/carenavigator-notebooklm-source.md`: concise mission, market, product, and technology narrative.
- `docs/kb-enhancement/domain-scope.md`: formal domain boundaries and the in-scope/out-of-scope table.
- `docs/kb-enhancement/structure-map.md`: taxonomy of the knowledge base.
- `src/app.module.ts`: top-level module map.
- `src/modules/knowledge-base/services/knowledge-base.service.ts`: the retrieval pipeline.
- `src/modules/assistant/services/assistant.service.ts`: the conversation path.
- `src/modules/assistant/services/safety.service.ts`: the medical safety boundary.
- `src/modules/content/services/content.service.ts`: how published content enters the KB.
- `src/modules/premium/services/premium.service.ts`: report review and delivery workflow.
- `package.json`: runnable commands and dependencies.

## Mental Model

Think of CareNavigator as a school plus a library plus a guarded guide:

- The school teaches consumers how to use AI for health tasks.
- The library stores reviewed educational content as searchable vectors and text.
- The guarded guide answers from that library, refuses clinical boundary crossings, and points users toward the next useful resource.

That is the central design move: the platform does not try to be "AI doctor." It tries to make ordinary people safer and more capable in a world where AI health tools already exist.
