# Olá, eu sou o Mateus 👋

**Cientista de Dados | IA Generativa, LLMs, RAG e NLP | Python**

Cientista de dados com quase 2 anos de experiência em ciência de dados e IA generativa
na **Atos / Semantix**. Crio soluções em Python com LLMs, RAG, NLP e OCR para clientes,
de ponta a ponta: ingestão e tratamento de dados, busca vetorial, avaliação de qualidade
e publicação como API em cloud.

Também atuo como **arquiteto de soluções** em uma startup, onde lidero o desenvolvimento
de um aplicativo: defino a arquitetura, distribuo as tarefas, reviso código e oriento a
equipe nas boas práticas de engenharia.

<details>
<summary><b>English summary</b></summary>

Data scientist with almost 2 years of experience in data science and generative AI at
Atos / Semantix, building Python solutions with LLMs, RAG, NLP and OCR for clients, from
data ingestion and vector search to automated evaluation and cloud APIs. I also work as a
solutions architect at a startup, leading the development of an app built on microservices.
</details>

## 🧠 O que eu faço

**IA generativa e RAG**
- Soluções RAG de ponta a ponta: ingestão de documentos, chunking, embeddings,
  indexação em banco vetorial, recuperação contextual e geração com Azure OpenAI
- Avaliação automática de respostas com LLM-as-judge e otimização iterativa de prompts,
  com tracking de experimentos e versionamento de prompts no MLflow
- Agentes de IA com LangChain e LangGraph

**NLP, OCR e dados**
- Extração estruturada de dados de documentos em PDF com OCR e LLMs
- Pipelines de coleta e análise de texto: web scraping, resumos, análise de sentimento
  e identificação de tópicos
- Tratamento de dados com Pandas, fuzzy matching, deduplicação e arquitetura
  medalhão (Bronze, Silver, Gold) para KPIs e dashboards

**Engenharia e arquitetura**
- APIs com FastAPI e microsserviços em Rust (Axum, Tokio), com Docker e Terraform
- Padrões de confiabilidade: idempotência, retry, deduplicação e Outbox sobre PostgreSQL
- Testes unitários, de integração e E2E, e esteiras de CI/CD

## 🛠️ Stack

| Área | Ferramentas |
| --- | --- |
| Linguagens | **Python**, SQL, Rust, TypeScript, JavaScript, Java |
| IA e ML | LLMs, RAG, NLP, LangChain, LangGraph, OpenAI API, Azure OpenAI, Gemini, embeddings, OCR (Tesseract), MLflow |
| Dados | Pandas, ETL, web scraping (Requests, BeautifulSoup, Playwright), PostgreSQL, pgvector, ChromaDB, Neo4j |
| Back-end e front-end | FastAPI, APIs REST, OpenAPI, microsserviços, Axum, React |
| Cloud e DevOps | Azure, AWS, Google Cloud, Oracle Cloud, Docker, Terraform, CI/CD, GitHub Actions |

## 🚀 Projetos

### Projeto pessoal

**[Hybrid LLM Chat](https://github.com/mateussroque/llm-local-chat)** · projeto pessoal<br>
Chat que roda um LLM local (Qwen3 1.7B via Ollama) e registra latência, tokens e custo
de cada resposta, para medir quando um modelo local substitui chamadas pagas a LLMs na
nuvem. Rust/Axum com streaming SSE, React e TypeScript, PostgreSQL, testes E2E com o
modelo real e CI no GitHub Actions.

### Na Atos / Semantix (código privado do cliente)

**Análise inteligente de contratos**<br>
Processamento de documentos jurídicos em PDF, DOC e DOCX para apoiar a revisão de
contratos: extração de informações, identificação de cláusulas relevantes, classificação
de riscos e alertas personalizados. Inclui painel de uso com tokens de entrada e saída,
estimativa de custo de IA por usuário e exportação em CSV.

**RAG + AutoPrompt: avaliação e otimização de LLMs**<br>
Solução RAG de ponta a ponta (chunking, embeddings, ChromaDB, Azure OpenAI) com avaliação
automática por LLM-as-judge e uma biblioteca que gera, compara e promove novas versões de
prompts, com tracking de experimentos no MLflow, FastAPI, Docker e CI. Torna a qualidade
das aplicações de IA mensurável e rastreável.

**Monitoramento de mídia com NLP**<br>
Pipeline modular que encontra e coleta notícias sobre uma marca em portais de comunicação
(Requests, BeautifulSoup e Playwright para páginas dinâmicas) e usa LLMs para resumos,
análise de sentimento e tópicos, com dashboard de volume de citações e menções críticas.

**ZORA: qualificação inteligente de leads** · hackathon de IA da Atos<br>
Em 2 dias, com um time de 4 pessoas: OCR de crachás coletados em eventos, estruturação com
agentes de IA, fuzzy matching e deduplicação com a base de visitantes (Pandas),
classificação de interesse com LLMs e revisão humana quando a confiança da IA é baixa.
Um processo manual que levava dias passou a rodar em segundos.

### Arquitetura de soluções em startup

**LegalJus** · arquiteto de soluções<br>
Arquitetura de microsserviços de um aplicativo de atendimento e gestão de casos:
atendimento via WhatsApp, chatbot com LLM e transferência para humano, fila de casos com
priorização, OCR local e requisitos de LGPD.

**MS WhatsApp API: integração multi-provider** · arquitetura e desenvolvimento de ponta a ponta<br>
Microsserviço de integração com WhatsApp independente de provedor, com adapters para
Meta Cloud API e Twilio. Backend em Rust (Axum, Tokio) com APIs REST, idempotência,
retry, deduplicação de webhooks e processamento assíncrono com worker e padrão Outbox
sobre PostgreSQL. Contratos OpenAPI, testes unitários, de integração e E2E, Docker e
Terraform.

**FinPlay** · arquiteto de soluções<br>
Plataforma financeira com carteira digital e pagamentos (PIX, saque, transferências),
partindo de especificações formais (OpenAPI, BPMN). Rust, React, PostgreSQL, eventos
com Kafka e Outbox, ledger de partidas dobradas e deploy multicloud com Terraform.

### Acadêmico

**[Rosa & Cia](https://github.com/mateussroque/rosa-cia)** · projeto final da SPTech, cliente real<br>
E-commerce, gestão e analytics para uma floricultura de São Paulo com mais de 30 anos,
feito por um time de 6 pessoas (React, Spring Boot, FastAPI, RabbitMQ, AWS). Desenvolvi
o front-end administrativo: PDV de balcão, agendamento de entrega e retirada com cálculo
de frete, dashboard financeiro e gestão de clientes, em React com Atomic Design.

*O código de projetos profissionais é privado. Os detalhes acima descrevem a
arquitetura e as técnicas usadas.*

## 🎓 Formação e certificações

- **Tecnólogo em Análise e Desenvolvimento de Sistemas**, São Paulo Tech School (SPTech),
  2024 a 2026. Faculdade de tecnologia com estágio integrado em empresas parceiras e
  projetos semestrais em sprints para clientes reais.
- **Técnico em Informática**, Etec de Itaquera, 2022 a 2024
- GitHub Foundations (GH-900), GitHub / Microsoft
- Building RAG Agents with LLMs, NVIDIA Deep Learning Institute
- Supervised Machine Learning: Regression and Classification, DeepLearning.AI
- Large Multimodal Model Prompting with Gemini, DeepLearning.AI / Google Cloud

## 📫 Contato

[LinkedIn](https://www.linkedin.com/in/mateussroque/) · mmateusrp@gmail.com
