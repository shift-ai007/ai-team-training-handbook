# AI Team Training Handbook

A comprehensive guide for organizations building internal AI capabilities. Covers curriculum design, hands-on exercises, workshop facilitation, and long-term adoption strategies — from executive awareness to developer proficiency.

## The AI Skills Gap

Most organizations don't lack AI tools — they lack AI-literate teams. This handbook provides a structured approach to upskilling your workforce, whether you're training executives on AI strategy or developers on prompt engineering and model deployment.

## Training Tracks

### Track 1: Executive & Leadership (2 days)

**Goal**: Strategic understanding of AI capabilities, limitations, and ROI

| Day | Topic | Format |
|-----|-------|--------|
| 1 AM | AI Landscape: What's real vs hype in 2026 | Lecture + Discussion |
| 1 PM | Identifying AI Opportunities in Your Business | Workshop |
| 2 AM | AI Economics: Build vs Buy, TCO, ROI Framework | Case Studies |
| 2 PM | AI Governance, Risk, and Responsible AI | Panel + Exercise |

**Key Outcomes**:
- Evaluate AI vendor proposals with informed questions
- Identify 3-5 high-impact AI opportunities in their business unit
- Understand data requirements and infrastructure needs
- Set realistic timelines and budgets for AI initiatives

### Track 2: Product & Business Teams (3 days)

**Goal**: Translate business problems into AI solutions

| Day | Topic | Format |
|-----|-------|--------|
| 1 | Problem Framing: When AI is (and isn't) the answer | Workshop |
| 2 | Prompt Engineering & AI-Assisted Workflows | Hands-on Lab |
| 3 | Evaluating AI Output: Quality, Bias, Edge Cases | Project |

**Hands-on Exercise**: Build an AI-powered workflow using Claude/GPT APIs:
```python
# Day 2 Lab: Customer support ticket classifier
from anthropic import Anthropic

client = Anthropic()

def classify_ticket(ticket_text: str) -> dict:
    response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=200,
        messages=[{
            "role": "user",
            "content": f"""Classify this support ticket:
            
            {ticket_text}
            
            Return JSON with: category, priority (1-5), suggested_team, summary"""
        }]
    )
    return parse_json(response.content[0].text)
```

### Track 3: Engineering Teams (5 days)

**Goal**: Build, deploy, and maintain production AI systems

| Day | Topic | Format |
|-----|-------|--------|
| 1 | LLM APIs, Prompt Engineering, Tool Use | Code Lab |
| 2 | RAG Architecture: Embeddings, Vector DBs, Retrieval | Build Project |
| 3 | AI Agent Design Patterns | Build Project |
| 4 | MLOps: CI/CD, Monitoring, Cost Optimization | Infrastructure Lab |
| 5 | Security, Guardrails, and Production Hardening | Capstone |

**Day 2 Project**: Build a RAG system from scratch:
```python
# Minimal RAG pipeline
from sentence_transformers import SentenceTransformer
import chromadb

# 1. Embed documents
model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = model.encode(documents)

# 2. Store in vector DB
client = chromadb.Client()
collection = client.create_collection("knowledge_base")
collection.add(documents=documents, embeddings=embeddings, ids=ids)

# 3. Retrieve and generate
query_embedding = model.encode([user_question])
results = collection.query(query_embeddings=query_embedding, n_results=5)
context = "
".join(results['documents'][0])

# 4. Generate answer with context
answer = llm.generate(f"Context: {context}

Question: {user_question}")
```

### Track 4: Data Teams (4 days)

**Goal**: Prepare data infrastructure for AI workloads

| Day | Topic | Format |
|-----|-------|--------|
| 1 | Data Quality for AI: What Models Actually Need | Assessment |
| 2 | Feature Engineering & Feature Stores | Hands-on |
| 3 | Data Pipelines for ML: Batch + Streaming | Build Lab |
| 4 | Data Governance & AI Compliance (GDPR, SOC2) | Workshop |

## Workshop Facilitation Guide

### Before the Workshop

- [ ] Assess current team skill levels (survey)
- [ ] Set up cloud environment with pre-configured notebooks
- [ ] Prepare datasets relevant to the company's domain
- [ ] Create Slack/Teams channel for ongoing questions
- [ ] Brief leadership on expected outcomes and timelines

### During the Workshop

- **Ratio**: 30% lecture, 70% hands-on
- **Pair programming**: Mix experienced and junior participants
- **Real problems**: Use the company's actual data where possible
- **Fail fast**: Encourage experimentation, celebrate instructive failures

### After the Workshop

- [ ] Share all materials via internal wiki
- [ ] Set up monthly AI office hours
- [ ] Create "AI Champions" program (1 per team)
- [ ] Track AI project launches by training graduates
- [ ] Schedule 90-day follow-up assessment

## Measuring Training ROI

| Metric | How to Measure | Target |
|--------|---------------|--------|
| AI projects launched | Count new AI initiatives post-training | 2+ per team within 90 days |
| Time to first AI feature | Track from idea to production | < 30 days |
| AI tool adoption | Usage metrics of AI tools | 80%+ daily active users |
| Cost savings | Before/after process comparison | 20%+ efficiency gain |
| Employee confidence | Survey: "I can identify AI opportunities" | 4+/5 average |

## Common Pitfalls

1. **Training without infrastructure** — don't teach teams to build AI if they can't deploy it
2. **One-time event** — training is a journey, not a workshop. Plan for ongoing enablement
3. **Too theoretical** — every concept needs a hands-on exercise with real data
4. **Ignoring change management** — technical skills without organizational buy-in = shelfware
5. **No follow-up** — the real learning happens in the first project after training

## Curriculum Templates

See the [docs/](docs/) folder for detailed curriculum templates:
- [docs/executive-ai-curriculum.md](docs/executive-ai-curriculum.md) — Executive track detailed syllabus
- [docs/developer-ai-bootcamp.md](docs/developer-ai-bootcamp.md) — 5-day developer bootcamp plan

## About

This handbook is maintained by [ShiftAI](https://shift-ai.cloud/ai-training-enablement/), an AI consulting firm that delivers hands-on [AI training and enablement programs](https://shift-ai.cloud/ai-training-enablement/) for enterprise teams. Our training approach is built on real-world implementation experience — every instructor has shipped production AI systems.

## License

MIT License — adapt freely for your organization's training needs.
