# 5-Day Developer AI Bootcamp Curriculum

Intensive hands-on bootcamp for software engineers transitioning to AI development. Participants build three production-quality AI systems by the end of the week.

## Prerequisites

- Proficiency in Python
- Basic understanding of REST APIs
- Familiarity with Docker and cloud services
- No ML experience required

## Day 1: LLM APIs and Prompt Engineering

### Morning: Understanding LLMs (3 hours)

**Session 1: How LLMs Work (No Math Required)**
- Tokens, context windows, and temperature
- When to use GPT-4 vs Claude vs open-source models
- Cost calculation: tokens × price = budget planning

**Session 2: Prompt Engineering Patterns**
- System prompts, few-shot examples, chain-of-thought
- Structured output (JSON mode, tool use)
- Prompt testing and evaluation frameworks

### Afternoon: Hands-On Lab (4 hours)

**Build**: An AI-powered code review bot
- Accept GitHub PR webhooks
- Analyze code changes using LLM
- Post inline review comments
- Handle rate limits and errors gracefully

```python
# Skeleton for participants
async def review_pull_request(pr_diff: str) -> list[dict]:
    """Analyze a PR diff and return review comments."""
    response = await llm.create(
        system="You are a senior code reviewer. Focus on bugs, security issues, and maintainability.",
        messages=[{"role": "user", "content": f"Review this diff:

{pr_diff}"}],
        tools=[{
            "name": "add_review_comment",
            "description": "Add a review comment to a specific line",
            "input_schema": {
                "type": "object",
                "properties": {
                    "file": {"type": "string"},
                    "line": {"type": "integer"},
                    "severity": {"enum": ["critical", "warning", "suggestion"]},
                    "comment": {"type": "string"}
                }
            }
        }]
    )
    return extract_comments(response)
```

## Day 2: RAG Architecture

### Morning: Embeddings and Vector Databases (3 hours)

- Text embeddings: what they are, how to choose models
- Vector database comparison: Chroma, Pinecone, Weaviate, pgvector
- Chunking strategies: fixed-size, semantic, recursive
- Hybrid search: vector + keyword (BM25)

### Afternoon: Build a RAG System (4 hours)

**Build**: Internal documentation search engine
- Ingest company docs (Confluence, Notion, or markdown)
- Chunk, embed, and index documents
- Build retrieval pipeline with reranking
- Generate answers with source citations

**Evaluation framework**:
```python
def evaluate_rag(test_questions: list[dict]) -> dict:
    """Evaluate RAG quality on test set."""
    results = {"correct": 0, "partial": 0, "wrong": 0, "no_answer": 0}
    
    for q in test_questions:
        answer = rag_pipeline.query(q["question"])
        # Check if retrieved docs contain the answer
        retrieval_score = calculate_retrieval_precision(answer.sources, q["expected_sources"])
        # Check if generated answer is correct
        answer_score = llm_judge(answer.text, q["expected_answer"])
        
        results[answer_score] += 1
    
    return results
```

## Day 3: AI Agent Design Patterns

### Morning: Agent Architecture (3 hours)

- ReAct pattern: Reasoning + Acting
- Tool use: function calling, structured outputs
- Multi-agent systems: orchestrator, specialist, critic
- Memory patterns: conversation, episodic, semantic

### Afternoon: Build an AI Agent (4 hours)

**Build**: A research assistant agent that can:
- Search the web for information
- Read and summarize documents
- Cross-reference multiple sources
- Generate a structured research report

## Day 4: MLOps and Production Deployment

### Morning: Production Infrastructure (3 hours)

- Model serving: API design, batching, caching
- Monitoring: latency, error rates, cost tracking
- Scaling: horizontal vs vertical, auto-scaling triggers
- Security: input validation, output filtering, PII handling

### Afternoon: Deploy to Production (4 hours)

**Build**: Deploy Day 2's RAG system to production
- Containerize with Docker
- Set up CI/CD pipeline
- Add monitoring and alerting
- Load test and optimize

## Day 5: Security, Guardrails, and Capstone

### Morning: AI Security (3 hours)

- Prompt injection attacks and defenses
- Output guardrails: content filtering, fact-checking
- Data privacy: PII detection, anonymization
- Compliance: SOC2, GDPR, HIPAA considerations for AI

### Afternoon: Capstone Project (4 hours)

**Capstone**: Teams of 3-4 build an AI solution for a real company problem
- 2 hours to build
- 1 hour to present
- 1 hour for feedback and awards

## Post-Bootcamp

### Week 1-4: Mentored Project
Each participant starts an AI project in their actual team, with weekly 30-minute check-ins from the instructor.

### Month 2-3: AI Champions Program
Graduates become AI champions in their teams — the go-to person for AI questions and project kickoffs.

---

This curriculum is designed and delivered by [ShiftAI's AI enablement team](https://shift-ai.cloud/ai-training-enablement/). We customize the content, datasets, and projects to match your organization's tech stack and business domain. Our [AI consulting practice](https://shift-ai.cloud/ai-consulting/) ensures training graduates have ongoing support as they build their first production AI systems.
