# NEWS DASHBOARD
## Software Requirements & Technical Design Specification

**Project Name:** News Dashboard  
**Project Type:** AI/ML-powered Web Application  
**Development Methodology:** Spec-Driven Development (SDD)  
**Version:** 1.1  
**Status:** Initial Specification  
**Technology Stack:** Python, Streamlit, SQLite, Sentence Transformers, Scikit-learn, Ollama

---
## Version 1.1 changes (agreed 2026-12-29)
Where these differ from the sections below, these apply.

1. Clustering: compare K-Means with agglomerative clustering on real articles.
2. A topic keeps its ID when related articles arrive.
3. "Today's topics" covers the last 48 hours (configurable).
4. Embed the title, description and opening paragraphs.
5. Choose the category dataset and rules before building classification.
6. Date questions in chat: filter by date, then rank by similarity.
7. FR-02 duplicate rules:
   - Same URL, same text: skip.
   - Same URL, changed text: update the article and record when.
   - Different URL, same publisher, same text: skip.
   - Different publisher, same text: keep, mark as a copy, count the text once in summaries.
   - Similar but not identical: keep.
8. News collection is manual only.
9. The application runs locally only.
10. Build order: storage, semantic search, clustering, classification,
    summarisation, chatbot, then trends and dashboard polish.

# 1. Project Overview

## 1.1 Introduction

The News Dashboard is an AI-powered web application designed to collect, process, organize, and summarize news articles from multiple online sources.

The application will automatically fetch news articles through RSS feeds, preprocess their content, generate semantic embeddings, group similar articles into topics, and generate concise summaries using Large Language Models (LLMs).

Users will interact with the collected information through an intuitive dashboard featuring topic-based news cards, semantic search, an AI-powered chatbot, and topic trend visualizations.

The primary objective is to transform fragmented news articles into organized, meaningful, and easily accessible information.

## 1.2 Problem Statement

Modern news consumption presents several challenges:

- Information is scattered across multiple news websites.
- Different publishers often report the same event.
- Readers must manually visit multiple websites to understand a developing story.
- Finding articles based on their actual meaning rather than exact keywords is difficult.
- Understanding broader news trends requires manually comparing multiple sources.

The News Dashboard addresses these problems by providing an automated, centralized news intelligence platform.

## 1.3 Project Objectives

The application aims to:

1. Automatically collect news articles from multiple RSS feeds.
2. Clean and standardize collected article data.
3. Detect and remove duplicate articles.
4. Generate semantic embeddings representing article meaning.
5. Group related articles using unsupervised machine learning.
6. Classify articles into predefined categories.
7. Generate AI-powered summaries of related news stories.
8. Implement semantic search for meaning-based article retrieval.
9. Develop a Retrieval-Augmented Generation (RAG) chatbot.
10. Visualize topic popularity and coverage trends.
11. Provide an intuitive interface through Streamlit.

---

# 2. Scope of the Project

## 2.1 In-Scope Features

The first version of the application will include:

| Module | Description |
|---|---|
| News Collection | Fetch articles from RSS feeds |
| Data Processing | Clean, normalize, and validate article content |
| Deduplication | Identify and remove duplicate articles |
| Embedding Generation | Convert article text into numerical vectors |
| Topic Clustering | Group semantically similar articles |
| News Classification | Categorize articles into predefined categories |
| Topic Summarization | Generate summaries for clustered articles |
| Semantic Search | Retrieve articles based on contextual meaning |
| AI Chatbot | Answer questions using collected news articles |
| Trend Analysis | Visualize topic coverage over time |
| Dashboard | Present all information through a Streamlit interface |

## 2.2 Out-of-Scope Features (Version 1.0)

The following features are not part of the initial implementation:

- User authentication and account management.
- Personalized news recommendations.
- Mobile application development.
- Real-time breaking news notifications.
- Paid news API integrations.
- Social media sentiment analysis.
- Automatic article generation.
- Multi-language translation.
- Cloud deployment and distributed processing.

These may be considered for future releases.

---

# 3. Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Programming Language | Python 3.11+ | Core development |
| RSS Collection | feedparser | Fetch news articles |
| Data Manipulation | pandas | Data processing |
| Database | SQLite | Persistent storage |
| Embeddings | sentence-transformers | Semantic representation |
| ML Framework | scikit-learn | Clustering and classification |
| LLM Runtime | Ollama | Local language model execution |
| Frontend | Streamlit | Web dashboard |
| Visualization | Plotly | Interactive charts |
| Numerical Computing | NumPy | Vector operations |
| Similarity Search | scikit-learn | Cosine similarity |
| Testing | pytest | Automated testing |
| Version Control | Git and GitHub | Source control |

### Initial Model Recommendations

**Embedding Model:**
- all-MiniLM-L6-v2

Purpose:
- Generate 384-dimensional sentence embeddings.
- Represent the semantic meaning of news articles.
- Support semantic similarity calculations.

**Clustering Algorithm:**
- K-Means

Purpose:
- Group articles into semantically similar clusters.

**Classification Algorithm:**
- Logistic Regression or Support Vector Machine (SVM).

Purpose:
- Categorize articles into predefined news categories.

**Language Model:**
- Llama-family model through Ollama.

Purpose:
- Generate topic summaries.
- Answer user questions through RAG.

The exact LLM will be selected based on available hardware and performance testing.

---

# 4. System Architecture

## 4.1 High-Level Architecture

The application will follow a modular, pipeline-based architecture.

RSS Feeds
    |
    v
News Collection Module
    |
    v
Data Cleaning & Validation
    |
    v
Duplicate Detection
    |
    v
SQLite Database
    |
    v
Embedding Generation
    |
    v
Topic Clustering
    |
    v
News Classification
    |
    v
Topic Summarization
    |
    v
Processed News Database
    |
    +------------------+
    |                  |
    v                  v
Semantic Search     Trend Analysis
    |                  |
    v                  v
RAG Chatbot         Dashboard
    |                  |
    +--------+---------+
             |
             v
       Streamlit UI

## 4.2 Architectural Components

### Component 1: Data Collection Layer

Responsible for retrieving news articles from configured RSS feeds.

### Component 2: Data Processing Layer

Responsible for:
- Text cleaning.
- HTML removal.
- Missing-value handling.
- URL normalization.
- Duplicate detection.
- Date normalization.

### Component 3: Machine Learning Layer

Responsible for:
- Embedding generation.
- Semantic similarity.
- Topic clustering.
- News classification.

### Component 4: AI Layer

Responsible for:
- Topic summarization.
- Context retrieval.
- Chatbot response generation.
- Source attribution.

### Component 5: Storage Layer

Responsible for maintaining:
- Original article information.
- Processed article content.
- Embeddings.
- Topic assignments.
- Generated summaries.
- Chat history, if enabled.

### Component 6: Presentation Layer

Responsible for displaying:
- News cards.
- Search results.
- Chat interface.
- Trend charts.
- Article source links.

---

# 5. Functional Requirements

Functional requirements define what the application must do.

## FR-01: News Collection

The system shall:

1. Fetch articles from configured RSS feeds.
2. Support multiple RSS sources.
3. Extract article title, URL, publisher, publication date, and description.
4. Retrieve full article content when accessible.
5. Store collected articles in SQLite.
6. Handle unavailable or malformed RSS feeds without terminating the entire collection process.
7. Support scheduled or manually triggered collection.

**Acceptance Criteria:**
- The system successfully retrieves valid articles from configured RSS feeds.
- Each article contains a unique identifier.
- Invalid articles are rejected or flagged.
- Previously collected articles are not repeatedly inserted.

## FR-02: Data Cleaning and Deduplication

The system shall:

1. Remove HTML tags and unnecessary markup.
2. Normalize whitespace.
3. Remove irrelevant characters.
4. Standardize timestamps.
5. Validate required fields.
6. Identify duplicate articles using normalized URLs and content similarity.

**Acceptance Criteria:**
- Processed article text does not contain HTML markup.
- Articles with identical canonical URLs are not duplicated.
- Missing required fields are handled appropriately.

## FR-03: Embedding Generation

The system shall:

1. Load a pretrained Sentence Transformer model.
2. Convert article text into numerical embeddings.
3. Generate embeddings for newly collected articles.
4. Store embeddings for reuse.
5. Calculate semantic similarity using cosine similarity.

**Acceptance Criteria:**
- Every successfully processed article has an associated embedding.
- Embeddings have consistent dimensions.
- Existing embeddings are not unnecessarily regenerated.

## FR-04: Topic Clustering

The system shall:

1. Use K-Means clustering to group similar articles.
2. Allow configurable cluster counts.
3. Assign each article a cluster identifier.
4. Identify representative articles within each cluster.
5. Handle insufficient data without crashing.

**Acceptance Criteria:**
- Articles with similar semantic content can be grouped together.
- Each clustered article has a cluster assignment.
- Cluster assignments can be retrieved from the database.

## FR-05: News Classification

The system shall classify articles into predefined categories.

Initial categories:

- Technology
- Business
- Politics
- Sports
- Entertainment
- Science
- Health
- World News

The system shall:

1. Prepare labeled training data.
2. Split the dataset into training and testing sets.
3. Train a classification model.
4. Evaluate classification performance.
5. Predict categories for newly collected articles.

**Acceptance Criteria:**
- Each successfully classified article receives a category.
- Model performance is evaluated using accuracy, precision, recall, and F1-score.
- Uncertain predictions can be marked as unknown.

## FR-06: Topic Summarization

The system shall:

1. Collect articles belonging to the same cluster.
2. Extract relevant information from their content.
3. Generate a concise topic summary using an LLM.
4. Identify common information across different publishers.
5. Avoid introducing information unsupported by the source articles.
6. Store generated summaries in the database.

**Acceptance Criteria:**
- Every eligible topic cluster has a generated summary.
- Summaries are concise and readable.
- Summaries are grounded in the collected articles.
- Source articles are accessible from the corresponding topic card.

## FR-07: Semantic Search

The system shall:

1. Accept natural-language search queries.
2. Generate embeddings for user queries.
3. Compare query embeddings with stored article embeddings.
4. Rank articles according to cosine similarity.
5. Display the most relevant results.
6. Provide article titles, publishers, dates, and links.

Example:

Search Query: "Electric cars"

Expected relevant results may include:
- Electric vehicle sales.
- Tesla market performance.
- EV battery technology.
- Electric vehicle charging infrastructure.

**Acceptance Criteria:**
- Search results are based on semantic similarity rather than exact keyword matching alone.
- Results are ranked by relevance.
- Relevant article metadata is displayed.

## FR-08: RAG Chatbot

The system shall provide a chatbot capable of answering questions using collected news articles.

The chatbot shall:

1. Accept natural-language questions.
2. Convert questions into embeddings.
3. Retrieve relevant articles.
4. Construct a contextual prompt.
5. Send the prompt and retrieved context to the LLM.
6. Generate a response grounded in retrieved information.
7. Include references to supporting articles.
8. Indicate when sufficient information is unavailable.

Example questions:

- What happened in technology today?
- What are the latest developments in AI?
- Why are electric vehicle stocks trending?
- What are the major sports stories this week?
- Compare how different publishers reported this event.

**Acceptance Criteria:**
- Answers are generated using retrieved article context.
- Supporting sources are displayed.
- The chatbot does not knowingly fabricate news information.
- Insufficient evidence produces an appropriate response.

## FR-09: Trend Analysis

The system shall:

1. Track the number of articles associated with each topic.
2. Calculate topic coverage over selected periods.
3. Display the most frequently covered topics.
4. Visualize topic popularity using charts.
5. Allow filtering by date and category.

**Acceptance Criteria:**
- Topic coverage can be calculated from stored articles.
- Charts display meaningful coverage statistics.
- Users can identify topics receiving increased coverage.

Note: Article volume represents media coverage, not necessarily public interest or sentiment.

## FR-10: Dashboard Interface

The Streamlit application shall contain four primary sections.

### Home
- Display today's major topics.
- Show topic cards.
- Include generated summaries.
- Display the number of related articles.
- Provide links to original articles.

### Search
- Accept natural-language queries.
- Display semantically relevant articles.
- Support category and date filters.

### Chat
- Provide a conversational interface.
- Display AI-generated answers.
- Show supporting article references.

### Trends
- Display topic coverage charts.
- Show the most covered categories.
- Provide date-based filtering.

---

# 6. Database Design

The application will initially use SQLite.

## 6.1 Articles Table

| Column | Data Type | Description |
|---|---|---|
| article_id | INTEGER | Primary key |
| title | TEXT | Article title |
| url | TEXT | Original article URL |
| source | TEXT | Publisher name |
| description | TEXT | RSS description |
| content | TEXT | Extracted article content |
| published_at | DATETIME | Publication timestamp |
| category | TEXT | Predicted category |
| cluster_id | INTEGER | Assigned topic cluster |
| created_at | DATETIME | Collection timestamp |

## 6.2 Embeddings Table

| Column | Data Type | Description |
|---|---|---|
| embedding_id | INTEGER | Primary key |
| article_id | INTEGER | Associated article |
| embedding | BLOB | Serialized embedding vector |
| model_name | TEXT | Embedding model |
| created_at | DATETIME | Generation timestamp |

## 6.3 Topics Table

| Column | Data Type | Description |
|---|---|---|
| topic_id | INTEGER | Primary key |
| topic_name | TEXT | Generated topic label |
| summary | TEXT | AI-generated summary |
| article_count | INTEGER | Number of related articles |
| created_at | DATETIME | Topic creation time |
| updated_at | DATETIME | Last update |

## 6.4 RSS Sources Table

| Column | Data Type | Description |
|---|---|---|
| source_id | INTEGER | Primary key |
| source_name | TEXT | Publisher name |
| feed_url | TEXT | RSS feed URL |
| category | TEXT | Default category |
| is_active | BOOLEAN | Feed availability |

Database relationships:

- One RSS source can publish multiple articles.
- One topic can contain multiple articles.
- Each article can have an associated embedding.
- Each article belongs to one assigned topic cluster at a time.

---

# 7. Non-Functional Requirements

## 7.1 Performance

- The dashboard should load within a reasonable time.
- Previously generated embeddings should be reused.
- Database queries should be optimized.
- Model inference should not unnecessarily block unrelated dashboard operations.

## 7.2 Reliability

- RSS feed failures should not crash the application.
- Database transactions should protect stored information.
- Invalid model outputs should be handled gracefully.
- The system should recover from interrupted collection processes.

## 7.3 Scalability

- The application should support adding more RSS feeds.
- Modules should be independently maintainable.
- The architecture should allow migration from SQLite to PostgreSQL.
- Embedding storage should be replaceable with a vector database if required.

## 7.4 Maintainability

- Follow modular Python development practices.
- Use meaningful function and variable names.
- Maintain clear documentation.
- Separate configuration from application logic.
- Include automated tests.

## 7.5 Privacy and Security

- Do not expose API keys or credentials in source code.
- Store secrets in environment variables.
- Respect publisher access restrictions and applicable website terms.
- Store article metadata and links alongside collected content.
- Do not bypass paywalls or access controls.

---

# 8. Proposed Project Structure

news-dashboard/
│
├── app.py
│
├── config/
│   ├── settings.py
│   └── rss_sources.py
│
├── data/
│   ├── news.db
│   └── models/
│
├── src/
│   │
│   ├── ingestion/
│   │   ├── rss_collector.py
│   │   └── article_extractor.py
│   │
│   ├── preprocessing/
│   │   ├── text_cleaner.py
│   │   └── deduplicator.py
│   │
│   ├── embeddings/
│   │   ├── embedding_generator.py
│   │   └── similarity.py
│   │
│   ├── clustering/
│   │   └── topic_clustering.py
│   │
│   ├── classification/
│   │   ├── train_classifier.py
│   │   └── predict_category.py
│   │
│   ├── summarization/
│   │   └── topic_summarizer.py
│   │
│   ├── chatbot/
│   │   ├── retriever.py
│   │   ├── rag_pipeline.py
│   │   └── llm_handler.py
│   │
│   ├── analytics/
│   │   └── trend_analyzer.py
│   │
│   ├── database/
│   │   ├── db_manager.py
│   │   └── models.py
│   │
│   └── utils/
│       └── helpers.py
│
├── pages/
│   ├── home.py
│   ├── search.py
│   ├── chat.py
│   └── trends.py
│
├── tests/
│   ├── test_ingestion.py
│   ├── test_preprocessing.py
│   ├── test_embeddings.py
│   ├── test_clustering.py
│   ├── test_search.py
│   └── test_chatbot.py
│
├── notebooks/
│   ├── exploratory_analysis.ipynb
│   └── model_experiments.ipynb
│
├── .env.example
├── .gitignore
├── requirements.txt
└── README.md

---

# 9. Development Roadmap

Development will be divided into seven major phases.

## Phase 1: News Collection and Storage

Tasks:
- Configure RSS sources.
- Implement RSS feed collection.
- Extract article metadata.
- Implement text cleaning.
- Implement duplicate detection.
- Create SQLite database.
- Store collected articles.

Deliverable:
A working news collection pipeline with persistent storage.

## Phase 2: Embedding Generation

Tasks:
- Install Sentence Transformers.
- Load the embedding model.
- Generate article embeddings.
- Calculate cosine similarity.
- Store and retrieve embeddings.

Deliverable:
A semantic representation of collected news articles.

## Phase 3: Topic Clustering

Tasks:
- Prepare embedding datasets.
- Implement K-Means.
- Experiment with different cluster counts.
- Assign cluster IDs.
- Identify representative articles.
- Evaluate clustering quality.

Deliverable:
Automatically grouped news articles.

## Phase 4: News Classification

Tasks:
- Prepare labeled news datasets.
- Perform exploratory data analysis.
- Train classification models.
- Evaluate model performance.
- Integrate the selected classifier.

Deliverable:
A functioning news categorization system.

## Phase 5: AI Summarization

Tasks:
- Install and configure Ollama.
- Select a suitable language model.
- Implement prompt templates.
- Generate cluster summaries.
- Store summaries.
- Validate summary quality and source grounding.

Deliverable:
AI-generated summaries for grouped news topics.

## Phase 6: Semantic Search and RAG Chatbot

Tasks:
- Implement query embedding generation.
- Implement article retrieval.
- Rank relevant documents.
- Construct contextual prompts.
- Integrate Ollama.
- Generate answers with citations.
- Test hallucination handling.

Deliverable:
A working semantic search engine and news chatbot.

## Phase 7: Dashboard and Visualization

Tasks:
- Develop Streamlit interface.
- Implement Home page.
- Implement Search page.
- Implement Chat page.
- Implement Trends page.
- Integrate all backend modules.
- Perform end-to-end testing.

Deliverable:
A complete, locally running News Dashboard.

---

# 10. Testing Strategy

Testing will be performed at multiple levels.

## 10.1 Unit Testing

Test individual components:

- RSS parsing.
- Text preprocessing.
- Duplicate detection.
- Embedding generation.
- Similarity calculation.
- Clustering.
- Classification.
- Article retrieval.
- Database operations.

## 10.2 Integration Testing

Verify that:

- RSS collection successfully stores articles.
- Stored articles can be converted into embeddings.
- Embeddings can be clustered.
- Clustered articles can be summarized.
- Retrieved articles provide context to the chatbot.
- All modules communicate correctly with the dashboard.

## 10.3 End-to-End Testing

Example test scenario:

1. Start the application.
2. Fetch news from RSS feeds.
3. Process the collected articles.
4. Generate embeddings.
5. Group related articles.
6. Generate topic summaries.
7. Open the Home page.
8. Search for "artificial intelligence".
9. Ask the chatbot about recent AI developments.
10. Verify that the response contains supporting article references.
11. Open Trends and verify topic coverage.

---

# 11. Success Metrics

The project will be evaluated using the following metrics.

| Component | Evaluation Metric |
|---|---|
| News Collection | Successful feed retrieval rate |
| Deduplication | Duplicate detection effectiveness |
| Embeddings | Semantic retrieval relevance |
| Clustering | Silhouette Score |
| Classification | Accuracy, Precision, Recall, F1 |
| Summarization | Factual consistency and readability |
| Semantic Search | Precision@K and Recall@K |
| RAG Chatbot | Answer relevance and citation correctness |
| Dashboard | Responsiveness and usability |

The system should prioritize reliable information retrieval and source-grounded responses over generating lengthy answers.

---

# 12. Spec-Driven Development Workflow

The project will follow a specification-first development approach.

For every feature, development will follow this sequence:

**Step 1: Define the Requirement**

Clearly describe what the feature must accomplish.

**Step 2: Create the Feature Specification**

Document:
- Purpose.
- Inputs.
- Outputs.
- Processing logic.
- Dependencies.
- Edge cases.
- Acceptance criteria.

**Step 3: Design the Implementation**

Determine:
- Required modules.
- Functions and classes.
- Database interactions.
- Model dependencies.
- Integration points.

**Step 4: Implement the Feature**

Write code strictly according to the approved specification.

**Step 5: Generate Tests**

Create unit and integration tests based on the acceptance criteria.

**Step 6: Validate the Implementation**

Run tests and verify that actual behavior matches the specification.

**Step 7: Update Documentation**

Record completed features, architectural changes, and unresolved issues.

No feature should be considered complete until its acceptance criteria are satisfied.

---

# 13. Definition of Done

A development task is considered complete when:

1. Its requirements are documented.
2. Its implementation matches the specification.
3. Relevant unit tests pass.
4. Integration tests pass where applicable.
5. Error handling is implemented.
6. Code is documented where necessary.
7. No existing functionality is broken.
8. Changes are committed to Git.

The overall project is considered complete when all seven development phases have been implemented and the application passes end-to-end testing.

---

# 14. Future Enhancements

Potential improvements for future versions include:

- Personalized news feeds.
- Breaking news detection.
- News sentiment analysis.
- Political bias comparison across publishers.
- Multilingual news processing.
- Advanced topic evolution tracking.
- User authentication.
- Cloud deployment.
- Vector database integration.
- Automated daily news briefings.
- Email-based news summaries.

---

# 15. Final Project Vision

The ultimate goal is to develop an intelligent news aggregation and analysis platform that goes beyond displaying articles.

Instead of simply showing users what different publishers have reported, the application should help them understand:

- What happened?
- Why is it important?
- What are the different perspectives?
- Which topics are receiving the most coverage?
- How are stories evolving over time?

The News Dashboard should function as a compact, AI-powered news intelligence system combining data engineering, natural language processing, machine learning, information retrieval, and generative AI.