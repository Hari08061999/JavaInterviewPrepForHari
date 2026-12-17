# Generative AI & AI-Engineering Questions (consolidated from prep folder)

195 unique questions from the GenAI/AI-engineer guides, syllabus and project notes. Items ending "[derived from guide heading]" were phrased from a guide or syllabus heading rather than copied from a question list, so treat them as study prompts. Many scenario questions come from the table of contents of one partially-extracted ebook. No answers.

## LLM & Transformer Fundamentals (19)

1. How would you discuss model selection in an interview without sounding brand-driven?
2. You're evaluating whether to use a mixture-of-experts model like Mixtral or DeepSeek versus a dense model for your production pipeline. What's your decision framework?
3. A foundation model keeps hallucinating numbers and dates in your financial assistant product, even when the correct data is in the context. What's your debugging and mitigation strategy?
4. Why did the industry shift from RNNs and LSTMs toward transformers? [derived from guide heading]
5. What is the attention mechanism in transformers? [derived from guide heading]
6. What is the difference between encoder and decoder transformer architectures? [derived from guide heading]
7. What are the major LLM providers and what API nuances should you know about? [derived from guide heading]
8. What are the fundamentals of LLMs that an AI engineer needs to know? [derived from guide heading]
9. How do LLMs work (text to tokens to probability distribution to next-token prediction), and what do context window, temperature, top-p, system prompt, hallucination, and tokens mean? [derived from guide heading]
10. What model types exist (LLMs, embedding models, diffusion models) and how do you choose between them (foundation model, multimodal, open vs closed weights, inference)? [derived from guide heading]
11. What are the differences between AI, ML, DL, Gen AI, and LLMs? [derived from guide heading]
12. What are the capabilities and categories of Gen AI models, and what are their applications? [derived from guide heading]
13. What are foundational, open-source, and closed-source LLMs, and how do GPT models and other popular players compare and evolve? [derived from guide heading]
14. What are Gen AI models with different modalities? [derived from guide heading]
15. What are the limitations of LLMs and how can they be mitigated? [derived from guide heading]
16. How does an LLM app differ from a traditional app? [derived from guide heading]
17. How do you set up and use OpenAI, Google Gemini, and Hugging Face LLM models? [derived from guide heading]
18. How do you handle hallucinations and moderate responses in an LLM application? [derived from guide heading]
19. What are LLM basics, tokens, embeddings, and the context window? [derived from guide heading]

## Prompt Engineering (7)

1. How should engineers approach prompt engineering? [derived from guide heading]
2. What is prompt engineering, and how do zero-shot, few-shot, chain-of-thought, system prompts, output format, and temperature affect output quality? [derived from guide heading]
3. What is instruction-based prompting, and how do you build complex prompts? [derived from guide heading]
4. What are zero-shot, one-shot, and few-shot prompting? [derived from guide heading]
5. What is chain prompting, chain-of-thought, self-consistency, and tree-of-thought prompting? [derived from guide heading]
6. How do you verify and control LLM output? [derived from guide heading]
7. What is prompt engineering? [derived from guide heading]

## RAG, Embeddings & Vector Databases (28)

1. How would you design a RAG system for internal documents?
2. What are common failure modes in RAG systems?
3. How would you reduce hallucinations in a support assistant?
4. Your RAG system has high recall (finds documents containing the answer) but low precision (also retrieves a lot of irrelevant documents). Your LLM is getting confused by the noise. How do you fix the retrieval quality?
5. You're storing 500 million document embeddings in Qdrant. Query latency is under 100ms in testing but degrades to 800ms under production load. Diagnose and fix.
6. How do you handle updates to your knowledge base in a vector database? If a source document is edited, how do you ensure stale embeddings are replaced and not just accumulated?
7. You're building a multi-tenant SaaS where each customer's documents must be strictly isolated. How do you design the vector database architecture?
8. Compare dense retrieval, sparse retrieval (BM25), and hybrid search. When does each approach win, and how would you implement hybrid in production?
9. You're using Firecrawl to ingest web pages for a RAG system, but 30% of crawled pages contain boilerplate (navigation menus, cookie banners, ads) that pollutes your embeddings. How do you clean this up?
10. You're building a real-time RAG system where documents in the knowledge base need to be updated within 5 seconds of a source change. How do you architect the ingestion pipeline?
11. How do you handle ingestion of mixed-format enterprise documents (PDFs with tables, Word docs, PowerPoints, images with text) consistently for a RAG pipeline?
12. You switch your embedding model from text-embedding-ada-002 to text-embedding-3-large for better quality. What breaks and what do you need to do?
13. You're building a multilingual RAG system for 15 languages. Your current English-only embedding model gives terrible results for non-English queries. How do you fix this?
14. What is the difference between late interaction (ColBERT) and bi-encoder models, and when would you use ColBERT in production despite its storage overhead?
15. How do you fine-tune an embedding model on domain-specific data, and what training data do you need?
16. Your embedding-based search works well for long documents but fails for very short queries (1-3 words). What's the root cause and how do you fix it?
17. What are embeddings and how are they produced and used? [derived from guide heading]
18. Why does RAG exist and how does the RAG architecture work? [derived from guide heading]
19. What are vector databases and what role do they play in RAG? [derived from guide heading]
20. What chunking and ingestion strategies are used in RAG, and what is advanced RAG? [derived from guide heading]
21. What are the main components of a RAG system (vector stores, embeddings, retrieval strategies)? [derived from guide heading]
22. What are embeddings and vector search, and how do cosine similarity, embedding models, dimensions, and vector databases enable semantic search? [derived from guide heading]
23. What is RAG and how does it reduce hallucinations (embed query, search vector DB, inject matching docs into the prompt, get a grounded answer)? [derived from guide heading]
24. What are chunking, retrieval, context stuffing, grounding, and re-ranking in a RAG pipeline? [derived from guide heading]
25. Which AI frameworks and tools (LangChain, LlamaIndex, Pinecone, Chroma, LLM APIs) are used to build RAG applications, and why? [derived from guide heading]
26. What are data loaders, splitters, embeddings, vector databases, retrievers, and top-K results in a LangChain RAG pipeline? [derived from guide heading]
27. What is LlamaIndex, and why choose LangChain over LlamaIndex (or the reverse)? [derived from guide heading]
28. What are RAG concepts? [derived from guide heading]

## Agents, Tools & MCP (46)

1. When would you choose a workflow over an agent?
2. When would you avoid using an agent entirely?
3. How would you test a tool-calling assistant that can send emails or update records?
4. Your LangGraph agent gets stuck in a loop, calling the same tool 15 times with slightly different parameters before timing out. Users see a 60-second hang. What do you do?
5. You're building a multi-step research agent using CrewAI. In testing it works great, but in production it's 10x slower and costs 40x more than expected. Walk me through your investigation.
6. How would you design an AutoGen agent system that handles partial failures gracefully - for example, when one of five parallel sub-agents fails mid-task?
7. An agent is making real-world side effects (sending emails, updating databases). How do you ensure it doesn't take irreversible actions when it's confused or operating on bad data?
8. You need to evaluate which agent framework (LangGraph vs. CrewAI vs. AutoGen vs. custom) to use for a complex, long-running enterprise workflow. What's your evaluation criteria?
9. Your chatbot's conversation history is hitting the context window limit after 30 messages and the model starts forgetting earlier details. What's your architecture for long-term memory?
10. You're using a key-value memory store to persist user preferences. Users report the chatbot remembering things wrong - it mixes up two users' preferences and occasionally hallucinates remembered facts. Debug this.
11. When would you use a knowledge graph memory system vs. a vector store for an AI assistant? Give a concrete scenario where choosing wrong would break the product.
12. How do you handle memory staleness in a production agent? If a user changed jobs six months ago, your agent might still refer to their old company.
13. Design a scratchpad memory system for a complex reasoning agent that needs to track intermediate steps, failed hypotheses, and open questions across a 50-step task.
14. You have a supervisor agent delegating tasks to 5 worker agents. The supervisor keeps assigning the same subtask to the wrong specialist agent. How do you fix routing accuracy?
15. You're building a swarm of 20 agents that coordinate without a central supervisor (peer-to-peer). How do you prevent redundant work and ensure agents don't contradict each other?
16. Explain the Agent-to-Agent (A2A) protocol and describe a scenario where you'd use it over a supervisor-worker pattern.
17. How do you implement a circuit breaker pattern for agent-to-agent calls in a hierarchical multi-agent system?
18. How do you evaluate whether a multi-agent architecture is actually better than a single larger model for a given task? What's your benchmark methodology?
19. Your LLM agent is calling an external API tool and occasionally passes malformed parameters, causing hard failures. The LLM can't recover because it doesn't see the actual error. How do you fix this?
20. You're building a SQL analytics tool for an LLM agent. Users are complaining that generated queries are slow and occasionally time out on large tables. How do you make this production-safe?
21. How do you handle authentication and credential management when your agent needs to call 10 different external APIs?
22. Your code interpreter tool executes user-directed Python code inside an agent. A user tricks the agent into running os.system('rm -rf /'). How did this happen and how do you prevent it?
23. Design a tool registry system for a large-scale agent that has access to 200+ tools. How do you prevent tool selection errors and prompt bloat?
24. Your agent uses a browser tool to perceive web pages, but it's unreliable on JavaScript-heavy SPAs. It either reads empty pages or gets the loading skeleton. Fix it.
25. You're using a ReAct agent for a complex task and it keeps taking unnecessary actions (fetching the same URL twice, running calculations it already has the answer to). How do you improve its efficiency?
26. When would you use Tree-of-Thoughts (ToT) over ReAct, and what are the computational trade-offs in production?
27. Your Plan-and-Execute agent builds a good plan but consistently fails at execution step 3 out of 7, causing the entire task to fail. How do you make the execution phase more robust?
28. Explain the Reflexion framework and describe how you'd implement it in a production coding agent that needs to self-improve from test failures.
29. How would you apply the OODA Loop framework to build an adaptive AI agent that responds to unexpected changes in its environment during task execution?
30. How would you implement tool permissioning for an AI agent with different access levels for different user roles (e.g. read-only analyst, editor, admin)?
31. What is function calling (tool calling) in LLMs? [derived from guide heading]
32. When should you use agent frameworks versus custom orchestration? [derived from guide heading]
33. How do you build a multi-agent system? [derived from guide heading]
34. How do you pick a framework among LangChain/LangGraph, CrewAI, and AutoGen? [derived from guide heading]
35. What are LCEL, Runnables, workflows, and multi-agent concepts in advanced framework usage? [derived from guide heading]
36. How is memory managed in agents (short-term memory, long-term memory, and checkpointing)? [derived from guide heading]
37. How do you integrate tools into an agent (custom tools, connectors, decorators)? [derived from guide heading]
38. What is the ReAct pattern, and how do supervisor agents and inter-agent communication work in multi-agent systems? [derived from guide heading]
39. What is the right order to learn agentic AI in 2026? [derived from guide heading]
40. What are agentic systems, multimodal AI, and AI safety and evals as advanced specializations? [derived from guide heading]
41. What are the basics of LangChain, and how do you connect it with OpenAI and with a free LLM such as Llama? [derived from guide heading]
42. What are chains in LangChain, and how do LCEL chains and Runnables work? [derived from guide heading]
43. What are output parsers in LangChain and why are they needed to reformat LLM responses? [derived from guide heading]
44. How does memory work in LangChain, and what are prompt templates? [derived from guide heading]
45. How would you build a chatbot app with LangChain? [derived from guide heading]
46. What is the OpenAI API orchestration framework, and why choose LangChain over using the OpenAI API directly? [derived from guide heading]

## Spring AI / Java for AI (4)

1. How do a Java developer's existing strengths (OOP and design patterns, REST API development, SQL and databases, distributed systems) transfer to AI projects? [derived from guide heading]
2. Why is Python the lingua franca of AI, and which Python skills (NumPy/Pandas, FastAPI, async/await, pytest and virtual environments) should a Java developer learn first? [derived from guide heading]
3. Explain Spring AI for integrating AI/ML model APIs into Java backends.
4. How did you implement RAG (Retrieval-Augmented Generation) using Spring AI?

## Fine-tuning & Evaluation (17)

1. How do you evaluate whether an LLM feature is good enough to ship?
2. How is testing AI systems different from testing traditional software?
3. What metrics would you track for an AI feature?
4. How would you compare two prompts or two models?
5. Design an evaluation framework for that assistant.
6. How would you explain evaluation to a product manager who only cares about speed?
7. What is the difference between offline evaluation and online monitoring?
8. Your company fine-tuned Llama 4 on internal documents and deployed it. Users are complaining it "forgot" general reasoning ability and now gives bizarre answers to common sense questions. What happened and how do you fix it?
9. You're building a product that uses both an open model (Llama 4) and a closed API (Claude or GPT). One day the closed API changes its behavior after a model update and your evals break. How do you build a system resilient to this?
10. You deployed a RAG system and users are complaining about answer quality, but your RAGAS metrics look fine. What might be going on?
11. How do you implement continuous evaluation (evals as CI/CD) for an LLM application that changes frequently?
12. Why do we split data into train, validation, and test sets, and which evaluation metrics matter? [derived from guide heading]
13. How do you evaluate LLM applications? [derived from guide heading]
14. When should you choose RAG versus fine-tuning versus prompt engineering? [derived from guide heading]
15. What are PEFT, LoRA, and QLoRA? [derived from guide heading]
16. What is the Hugging Face ecosystem and how do open-weight models differ from closed models? [derived from guide heading]
17. What is the difference between fine-tuning and prompting? [derived from guide heading]

## ML Basics (13)

1. What math do you actually need for AI engineering (linear algebra, calculus essentials, probability and statistics), and what should you master versus merely recognize? [derived from guide heading]
2. Why did Python win for AI work, and how do NumPy vectorization and Pandas data wrangling fit into the data Python ecosystem? [derived from guide heading]
3. What are the stages of the machine learning pipeline, and what often goes wrong in an ML project? [derived from guide heading]
4. What is the difference between supervised and unsupervised learning, and what is feature engineering? [derived from guide heading]
5. Why should you build baseline models first, and when do tree-based models beat deep learning in classical ML with Scikit-Learn? [derived from guide heading]
6. What unsupervised techniques are commonly used, and when should you not use deep learning? [derived from guide heading]
7. What is the bias-variance tradeoff and how does hyperparameter tuning relate to it? [derived from guide heading]
8. What is an artificial neuron, and what do activation functions do? [derived from guide heading]
9. How do forward and backward propagation work, and what are loss functions and optimizers? [derived from guide heading]
10. What are PyTorch tensors and autograd, and how do PyTorch and TensorFlow compare? [derived from guide heading]
11. How do custom datasets and dataloaders work in PyTorch? [derived from guide heading]
12. What are CNNs used for in computer vision, and what are RNNs and LSTMs used for with sequential data? [derived from guide heading]
13. What do loss, overfitting, RLHF, supervised vs unsupervised learning, epochs, and batch size mean? [derived from guide heading]

## MLOps & Deployment (20)

1. What is the difference between a demo AI app and a production AI system?
2. How do you talk about cost during AI system design interviews?
3. What would you log in a production RAG system?
4. You need to run inference on a 70B parameter model with a team that only has 2x A100 80GB GPUs. Latency is critical - under 500ms for a 200-token response. Walk me through your approach.
5. Design a webhook-based ingestion pipeline that reliably processes 10,000 events per minute with exactly-once semantics.
6. Your AI agent runs as a Docker container and works perfectly locally but crashes in Kubernetes after 10 minutes under load with an OOMKilled error. Debug and fix.
7. You're using Temporal to orchestrate a long-running AI workflow. An LLM call inside a Temporal activity times out after 30 seconds, but the actual generation takes 90 seconds for long documents. How do you fix this?
8. You need to decide between Temporal, Airflow, and a serverless function (Lambda / Cloud Run) for orchestrating an AI pipeline. Walk me through your decision process.
9. How do you handle GPU resource allocation efficiently in a Kubernetes cluster where multiple AI inference services compete for the same GPUs?
10. You're deploying a serverless AI endpoint (Cloud Run) that experiences cold start latency of 8-12 seconds, making it unusable for interactive users. How do you fix this?
11. Walk me through setting up a comprehensive observability stack for a production LLM application. What do you instrument and what do you alert on?
12. Your AI system is burning $50k/month in unexpected LLM API costs. The engineering team has no visibility into what's driving it. Design a cost governance system.
13. How do you manage cost and latency in LLM applications? [derived from guide heading]
14. What are the options and trade-offs for running models locally? [derived from guide heading]
15. How do you move a model from a notebook to a served API? [derived from guide heading]
16. What is high-performance model serving and which model formats are used for deployment? [derived from guide heading]
17. What are the stages of the MLOps lifecycle? [derived from guide heading]
18. How do you monitor and scale AI systems, and what cloud platforms and Kubernetes patterns are used for AI workloads? [derived from guide heading]
19. How would you build and ship a real-world AI project with FastAPI, a UI (Streamlit), Docker, and AWS? [derived from guide heading]
20. What does MLOps involve (model versioning with MLflow, model serving via APIs, monitoring and observability)? [derived from guide heading]

## Career Transition & Roadmap (21)

1. Why are you moving from software engineering into AI engineering?
2. Tell me about a time you found an important issue others missed.
3. Tell me about a time you worked through ambiguity.
4. Describe a time you automated something that saved time.
5. How do you respond when a project goes wrong?
6. How do you collaborate with developers who disagree with your concerns?
7. What is your biggest weakness in this transition?
8. How would you justify your value as a transition candidate over a candidate with more pure AI experience?
9. How do you answer when an interviewer asks about AI safety but your background is mainly QA?
10. Tell me about a time you improved quality without blocking delivery.
11. How do you make a portfolio project sound less like a tutorial clone?
12. How do you answer, 'Tell me about yourself,' for an AI engineering interview?
13. What interview mistake do transition candidates make most often?
14. What does success look like after 90 days in your first AI engineering role?
15. What are the four realistic AI role families (Applied AI Engineer, LLM Evaluation/AI Quality Engineer, AI Automation Engineer, ML/AI Platform Engineer) and how would you choose between them? [derived from guide heading]
16. What is your positioning story for moving from software engineer to AI engineer? [derived from guide heading]
17. What does a strong AI engineering portfolio contain, and how do you present portfolio work in an interview (project deep-dive framework)? [derived from guide heading]
18. What are the core system-design patterns you should master for an AI engineer interview? [derived from guide heading]
19. What is the difference between deterministic and probabilistic systems, and what does that mean for how software engineers build and verify AI systems? [derived from guide heading]
20. What is a sensible learning order for a Java developer moving into AI (Python, LLM basics and prompting, embeddings and RAG, frameworks, MLOps)? [derived from guide heading]
21. Why is building a simple RAG app on an LLM API the fastest practical path into AI engineering, and what does it force you to learn? [derived from guide heading]

## Project-specific (GenAI project) (10)

1. Describe the AI-Powered Profile Onboarder project (Django, DRF, MySQL, Celery, Redis): how does resume parsing with PyMuPDF, regex, and an LLM (OpenAI or LLaMA) extract structured data from PDF resumes? [derived from guide heading]
2. How does the AI-Powered Profile Onboarder calculate a profile score (0-100) with suggestions, and how does the profile status lifecycle (Created, Reviewed, Open to Work, Not Interested) work? [derived from guide heading]
3. How did the AI-Powered Profile Onboarder secure PII (encrypted PII, role-based access) and use Celery and Redis for background processing and email notifications? [derived from guide heading]
4. Describe the AI-Driven Bank Statement Analyzer project: how do OCR and LLMs extract and classify transactions (salary, rent, utilities) from PDF or scanned statements? [derived from guide heading]
5. How does the Bank Statement Analyzer detect recurring payments and fraud or anomalies, and how does it adapt to multiple statement formats using Gen AI? [derived from guide heading]
6. Describe the CertiFlow project: how does a vision-capable multi-modal LLM extract metadata from certificates and map it to a predefined JSON schema? [derived from guide heading]
7. How does CertiFlow validate extracted data for consistency and push it into SQL/NoSQL tables? [derived from guide heading]
8. Describe the MediVault AI project: how does it parse multi-test medical checkup reports and store normalized results into existing database tables? [derived from guide heading]
9. How would you design MediVault AI to scale to large volumes of reports at a hospital or diagnostic center? [derived from guide heading]
10. How would you build an AI Caption Generator project, and what AI concepts does it exercise? [derived from guide heading]

## Other (10)

1. What is prompt injection and why should engineers care?
2. Design an AI assistant for customer support agents.
3. How would you design fallback behavior for an AI assistant?
4. Design an internal AI copilot for QA teams.
5. How do you detect and respond to prompt injection attacks on a production AI agent that has access to email and calendar tools?
6. Your AI agent is deployed in a medical information context. A user appears to be in distress and asks the agent to provide dosage information for a medication. How do you design safety rails for this scenario?
7. Your company deploys an AI agent to 10,000 employees. Within 24 hours, some employees are using it to generate content that violates company policy. How do you implement guardrails retroactively while minimizing disruption?
8. You're deploying an AI agent in a regulated industry (financial services). What compliance controls do you need at the infrastructure level?
9. How do you design an output validation layer that catches factual errors, hallucinations, and format violations before they reach the user?
10. How do AI coding assistants such as Cursor and GitHub Copilot fit into modern engineering workflows? [derived from guide heading]
