# GraphRAG-Powered Document Analysis

## Overview

This project demonstrates the power of Microsoft's GraphRAG technology for advanced document analysis and intelligent information retrieval. Rather than traditional keyword-based search, this system builds a comprehensive knowledge graph from textual data, enabling sophisticated question-answering capabilities that can reason across entire document collections.

GraphRAG transforms static documents into an intelligent, interconnected knowledge base that can answer both specific factual questions and broad analytical queries requiring synthesis of information from multiple sources. This project showcases these capabilities using cricket documentation as a demonstration dataset.

## Why GraphRAG?

### Beyond Simple RAG
While traditional Retrieval-Augmented Generation (RAG) systems excel at finding semantically similar text chunks, GraphRAG takes a fundamentally different approach by constructing a knowledge graph from the source data. This graph-based structure provides a more organized and holistic understanding of the information, capturing not just individual facts but the relationships and connections between different concepts.

### Handling Complex Queries
GraphRAG's graph-based architecture enables it to answer "global questions" that require reasoning over the entire dataset—a significant limitation of many baseline RAG systems. By connecting disparate pieces of information through its knowledge graph, GraphRAG can provide comprehensive answers that synthesize information from multiple sources to address complex, analytical queries.

### Hierarchical Understanding
One of GraphRAG's key innovations is its ability to detect and summarize "communities" of densely connected nodes within the knowledge graph. This hierarchical approach provides insights at multiple levels of granularity—from high-level thematic understanding down to specific topic details—enabling users to explore information at the appropriate level of detail for their needs.

### Reduced Hallucinations
By grounding all responses in a factual knowledge graph constructed from the source documents, GraphRAG significantly reduces the risk of language models generating false or inconsistent information. Every answer is traceable back to specific entities, relationships, and facts extracted from the original text.

## How It Works: The Workflow

### 1. Indexing Phase

The indexing phase is where the knowledge graph is constructed from your source documents:

**Text Ingestion & Chunking**: Raw text documents are processed and segmented into smaller, manageable "TextUnits" that can be effectively analyzed by language models while preserving semantic coherence.

**Entity & Relationship Extraction**: Large Language Models analyze each text chunk to identify and extract entities (people, places, organizations, concepts), the relationships between them, and key claims or facts. This process transforms unstructured text into structured knowledge.

**Knowledge Graph Construction**: The extracted entities and relationships are assembled into a comprehensive knowledge graph, where nodes represent entities and edges represent the relationships between them.

**Hierarchical Community Detection**: The Leiden algorithm clusters the graph into a hierarchy of communities based on connection density. This creates natural groupings of related concepts and topics within the data.

**Community Summarization**: AI-generated summaries are created for each community, providing high-level overviews of the topics and themes within each cluster of related information.

### 2. Querying Phase

Once the knowledge graph is built, users can query the system using two complementary approaches:

**Global Search**: Designed for broad, analytical questions that require understanding of the entire dataset. Global search leverages the community summaries and hierarchical structure to generate comprehensive answers that synthesize information across the full knowledge base.

**Local Search**: Optimized for specific questions about particular entities or topics. Local search begins with relevant entities in the graph and explores their immediate connections and relationships to provide detailed, focused answers.

## Getting Started

### Prerequisites

- Python 3.10-3.12
- An API key for a supported LLM provider (OpenAI, Azure OpenAI, or local models via Ollama/similar)

### Installation and Setup

```bash
# 1. Install the GraphRAG library
pip install graphrag

# 2. Create a project directory and input folder
mkdir -p ./my-graphrag-project/input

# 3. Place your text files (.txt) into the input directory
# For example, to download a sample book:
# curl https://www.gutenberg.org/cache/epub/24022/pg24022.txt -o ./my-graphrag-project/input/sample.txt

# 4. Initialize the GraphRAG project
graphrag init --root ./my-graphrag-project
```

### Configuration

After running `graphrag init`, two important configuration files are created:

**.env**: Contains your API credentials and secrets. You must add your `GRAPHRAG_API_KEY` here.

**settings.yaml**: Contains the complete configuration for the GraphRAG pipeline, including model settings, processing parameters, and output configurations. For Azure OpenAI users, update the `api_base` and `deployment_name` for both chat and embedding models.

## Running the Pipeline

### 1. Build the Index

This command processes all documents in your input folder and constructs the knowledge graph:

```bash
graphrag index --root ./my-graphrag-project
```

**⚠️ Warning**: This operation can be time-consuming and expensive depending on your data size and chosen LLM provider. The indexing process makes numerous API calls to extract entities, relationships, and generate summaries.

### 2. Query Your Data

Once indexing is complete, you can ask questions using either search method:

**Global Query Example**:
```bash
graphrag query \
  --root ./my-graphrag-project \
  --method global \
  "What are the main themes in these documents?"
```

**Local Query Example**:
```bash
graphrag query \
  --root ./my-graphrag-project \
  --method local \
  "Tell me more about [a specific entity name from your documents]."
```

## Project Structure

Your GraphRAG project contains several important directories:

- **input/**: Source documents for processing
- **output/**: Generated knowledge graph data (entities, relationships, communities)
- **cache/**: Intermediate processing results for efficiency
- **prompts/**: Customizable prompt templates for different operations
- **logs/**: Processing logs and error information

## Example Queries

Based on the cricket dataset in this project, here are examples of the types of questions GraphRAG can answer:

**Global Questions** (using community summaries):
- "What are the main strategies in cricket?"
- "How has cricket evolved over time?"
- "What are the key differences between cricket formats?"

**Local Questions** (using entity relationships):
- "What equipment does a wicket-keeper use?"
- "How does the bowling process work?"
- "What are the main roles of fielders?"

## Contributing

We welcome contributions to improve this GraphRAG implementation! Here are ways you can contribute:

- **Bug Reports**: Submit issues for any problems you encounter
- **Feature Requests**: Suggest improvements or new capabilities
- **Documentation**: Help improve setup instructions and examples
- **Code Contributions**: Submit pull requests for enhancements

Please feel free to open an issue on the project's GitHub repository to discuss any contributions or problems you encounter.
