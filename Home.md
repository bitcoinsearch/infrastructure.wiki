Our data infrastructure aims to curate, process, and provide access to the depths of bitcoin's technical ecosystem.

Additional Resources:
- [[Detailed Workflow]]
- [[Sequence Diagram]]

# Objectives
* **Centralized Access**: Aggregate and organize data for efficient user and system access.
* **Discoverability**: Leverage topics and metadata for advanced search and contextual exploration.
* **Automation**: Automate ingestion, processing, and enrichment tasks, such as summarization and topic extraction to ensure up-to-date, actionable data.
* **Scalability**: Build adaptable systems to accommodate growing sources and evolving needs, while maintaining flexibility to integrate new tools and use cases.
* **Continuous Improvement**: Monitor performance and iterate based on feedback and metrics.

# Current Priorities

These are cross-cutting concerns and challenges that affect all stages of the data pipeline:
- [🧠 Audit and Document the Data Pipeline](#-audit-and-document-the-data-pipeline)
- [⚙️ Streamline Data Ingestion and Processing](#%EF%B8%8F-streamline-data-ingestion-and-processing)
- [⚖️ Develop Metrics to Guide Improvements](#%EF%B8%8F-develop-metrics-to-guide-improvements)
- [🔍 Improve Information Retrieval](#-improve-information-retrieval)
- [📡 Monitor System Health and Reliability](#-monitor-system-health-and-reliability)

Each action item is prefixed with an emoji that represents its current status: Backlog (📌), In Progress (🛠️), Done (✅).

## 🧠 Audit and Document the Data Pipeline
Analyze and document the scattered components of the data pipeline to uncover inconsistencies and define a unified framework for understanding our data infrastructure and enable better decision-making.
- ✅ Create a [Sources Explorer](https://bitcoinsearch.xyz/sources) for easy access to available sources, resources and individual documents.
  - ✅ Enhanced with [PR#150](https://github.com/bitcoinsearch/bitcoinsearch-app/pull/150)
- 🛠️ Replace `/sources` with `/explore` page, generalizing document exploration to include sources, authors, and tags. [PR#155](https://github.com/bitcoinsearch/bitcoinsearch-app/pull/155)
- 🛠️ Create a point of reference for the data infrastructure at [bitcoinsearch/infrastructure](https://github.com/bitcoinsearch/infrastructure).
- 🛠️ Address terminology inconsistencies across the infrastructure to simplify understanding and documentation.
   - See [Proposal for Terminology Standardization](https://github.com/bitcoinsearch/scraper/issues/89).
   - [[scraperV2]] is using this new terminology

## ⚙️ Streamline Data Ingestion and Processing
Establish a flexible and modular framework for ingesting and managing diverse data sources efficiently. This will create a more scalable and maintainable infrastructure for future growth.
- ✅ Introduced [[scraperV2]] with [PR#81](https://github.com/bitcoinsearch/scraper/pull/81)
- ✅ Add support for Bitcoin Core PR Review Club
- ✅ [Add new StackExchange scraper](https://github.com/bitcoinsearch/scraper/pull/90)
- 🛠️ Activate [[scraperV2]]
- 📌 Assess support for different types of sources: Research papers, Release docs, awesome-x pages, Twitter threads, Medium

## ⚖️ Develop Metrics to Guide Improvements
The data pipeline has many different levers to tweak, so it's hard to know what's going wrong, what to change, where to start. Introduce measurable evaluation strategies across the data pipeline. This will help identify weak points, assess changes, and guide data-driven decisions instead of relying on intuition.
- 🛠️ Research [[evaluation]] strategies for our RAG pipeline

## 🔍 Improve Information Retrieval
Develop strategies and tools to enable more precise and contextually relevant information retrieval, benefiting both current and future products.
- 🛠️ Research [[chunking]] strategies
- ✅ Create [topics-index](https://github.com/bitcoinsearch/topics-index) as a comprehensive list of topics that can be used across the infrastructure
- 📌 Refine topic extraction using the new topics-index and integrate into [[scraperV2]].

## 📡 Monitor System Health and Reliability
Ensure the data pipeline’s stability and quality through centralized monitoring and automated alerts.
- 📌 Central logging for data collection events
- 📌 Automated alerts for scraper failures or data collection issues

# Data Pipeline
![image](https://github.com/user-attachments/assets/f611a241-4be6-4499-b617-64e02681a2da)

The data pipeline can be broken down into the following stages that handle the complete lifecycle of data:

1. 🌍 [**Discover**](#-discover): Identify relevant data sources
2. 📥 [**Ingest**](#-ingest): Bring data into the system
3. ⚙️ [**Process**](#%EF%B8%8F-process): Make the data more useful
4. 🗂️ [**Store**](#%EF%B8%8F-store): Persist and organize the data
5. 🍽️ [**Serve**](#%EF%B8%8F-serve): Provide access points and efficient search/query capabilities
6. 💡 [**Consume**](#-consume): Retrieve and use the data to create value

## 🌍 Discover

Focuses on **WHAT data we need and where to find them**.

**CURRENT STATE**
- Sources are identified through human input.
- User can suggest sources for inclusion, but there is no establish pipeline to include those suggestions, it's manual work.

**AREAS FOR IMPROVEMENT and EXPLORATION**
- 📌 Automate source suggestion workflows.
- 📌 Automate source discovery using web crawlers, API monitors and aggregated lists (e.g awesome X pages)

## 📥 Ingest 

Focuses on **HOW to bring data into the system**.

**CURRENT STATE**
- **Sources Management**
	- Sources are managed through a registry of predefined knowledge sources. see [scraper/README.md](https://github.com/bitcoinsearch/scraper/blob/master/README.md)
	- Scheduling is done using **GitHub Actions** with nightly cron jobs for periodic updates, while one-off scrapers collect data on an ad hoc basis.
- **Data Collection**
	- Supported sources via [[scrapyV2]]
		- Documents in GitHub repositories (GitHub scraper)
		- Websites (scrapy scraper)
	- Original content is stored in its native format in `body_formatted` and identified by `type`.

**AREAS FOR IMPROVEMENT and EXPLORATION**
- Health, maintenance and usage of the `coredev` index that powers the CoreDev bot

## ⚙️ Process 

Focuses on **HOW to make the data more useful**.

**CURRENT STATE**
- Processing only happens on resources from the bitcoin-dev mailing list and Delving Bitcoin
- **Summarization**
	- The [summarizer](https://github.com/bitcoinsearch/summarizer) creates individual post summaries and combined thread summaries daily using `gpt-4-turbo-preview`.
	- Workflow inefficiencies: Duplicate storage (XML and Elasticsearch), questionable utility of individual summaries, and potential quality issues.
        - see [Thread Summaries Workflow Analysis and Proposal](https://github.com/bitcoinsearch/summarizer/issues/61)
- **Topic Extraction**
	- Current topic extraction relies on an outdated [list of Bitcoin-related topics](https://github.com/bitcoinsearch/llm-fine-tuning/blob/main/btc_topics.csv).
	- Primary and secondary topics as generated by topic extraction are not utilized anywhere on our data infrastructure.
- **Embeddings**
	- Vector embeddings generated using the document's title and summary using SentenceTransformer (`intfloat/e5-large-v2`). There's no cost, but the embedding size limit is 1024.
	- Outputs are stored in Elasticsearch but currently unused.

**AREAS FOR IMPROVEMENT and EXPLORATION**
- 📌 Integrate summarization into [[scraperV2]].
- 📌 Refine the summarization logic for individual summaries
  - see [Summary Efficiency Analysis](https://github.com/bitcoinsearch/summarizer/issues/62)
- 📌 Consideration of additional enrichment tasks, like named entity recognition or relationship mapping.
	- Identify key entities (e.g., people, topics, locations) within data
- 📌 Fix incorrect url in Combined Summaries ([isse#64](https://github.com/bitcoinsearch/summarizer/issues/64))

## 🗂️ Store

Focuses on **HOW to persist and organize the data**.

**CURRENT STATE**
- Elasticsearch stores all data, with full-text search support. It may be less effective at capturing semantic similarities between concepts.
- Bitcoin Transcripts are managed autonomously in their own GitHub repository, but also scraped for integration with Elasticsearch.
- Summaries are duplicated as XML files in the **summarizer**.

**AREAS FOR IMPROVEMENT and EXPLORATION**
- 📌 Implement a central **thread resource document** to consolidate summaries.
- 📌 Consolidate all data in Elasticsearch to avoid duplications (e.g., between XML files and index).

## 🍽️ Serve

Focuses on **HOW to make the data available for consumption**

**CURRENT STATE**
- **Access Methods**
	- The Bitcoin Search API serves as the primary interface for querying data, powering both Bitcoin Search and chat-btc.
	- API lacks documentation
- **Relevancy Challenges**
	- Poor relevancy ranking affects the usability of both search results and chat-btc responses.

**AREAS FOR IMPROVEMENT and EXPLORATION**
- 🛠️ Research improved ranking methodologies for Elasticsearch queries.
  - see [Elastic search shortcomings](https://github.com/bitcoinsearch/bitcoinsearch-app/issues/147)
- 📌 Better documentation for API

## 💡 Consume

**CURRENT STATE**
- **Bitcoin Search**: Displays search results from Elasticsearch using the Bitcoin Search API.
- **Chat-BTC**: ChatGPT wrapper using a RAG pipeline to fetch relevant documents for queries.
	- Retrieval Strategy
		1. Prompt `gpt-3.5-turbo` to extract keywords from user's last 10 questions
		2. Use keywords (or query as fallback) to get relevant documents from Bitcoin Search API
		3. Filter out StackExchange Questions
	- Response Generation
		- 7000 tokens context window
		- Include the last 4 to 6 messages of chat history
- **Bitcoin TLDR**: Displays Combine Summaries and individual Summaries
	- Currently in redesign