# Multi-Agent AI System

A Python-based **Multi-Agent AI System** that uses Large Language Models (LLMs) and specialized AI agents to automate web research, information extraction, content generation, and quality evaluation.

The project integrates **Google Gemini, LangChain, Tavily Search, and Streamlit** to create a collaborative AI workflow.

## Features

- **Multi-Agent Architecture:** Specialized agents collaborate to complete complex tasks.
- **Web Search:** Retrieves relevant information using Tavily Search.
- **Web Scraping:** Extracts content from webpages for further analysis.
- **AI-Powered Research:** Processes and summarizes information using Google Gemini.
- **Content Generation:** Generates structured responses based on collected research.
- **Quality Evaluation:** Reviews generated content for clarity, relevance, and completeness.
- **Interactive Interface:** Streamlit-based application for entering queries and viewing results.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | LLM orchestration and prompt chains |
| LangGraph | Multi-agent workflow orchestration, if configured |
| Google Gemini | Large Language Model |
| Tavily API | Real-time web search |
| BeautifulSoup | Web scraping and HTML parsing |
| Streamlit | Web application interface |
| python-dotenv | Environment variable management |

## Multi-Agent Architecture

The system is organized around four specialized components:

**1. Search Agent**

- Searches the web using Tavily.
- Retrieves relevant sources and information.

**2. Reader Agent**

- Extracts webpage content.
- Processes and organizes research material.

**3. Writer Chain**

- Generates structured content using the collected information.
- Produces clear, relevant responses.

**4. Critic Chain**

- Evaluates the generated output.
- Identifies areas for improvement in accuracy, clarity, and completeness.

### Workflow

```text
              User Query
                  |
                  v
             Search Agent
                  |
                  v
             Reader Agent
                  |
                  v
             Writer Chain
                  |
                  v
             Critic Chain
                  |
                  v
             Final Output
```

*The workflow is a conceptual overview; execution order depends on the application implementation.*

## Project Structure

```text
Multi_Agent_system/
|
