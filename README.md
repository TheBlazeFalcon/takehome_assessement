# Market Intelligence Pipeline — Technical Assessment

## Context

Organizations increasingly rely on automated systems to transform vast amounts of public information—global markets, commodities, geopolitics—into structured, actionable insights. These pipelines are critical for monitoring supply chains, identifying trends, and alerting analysts to significant shifts.

This exercise simulates building a prototype of such a workflow.

## Objective

Your goal is to build a small-scale pipeline that:

1. **Collects** unstructured data from multiple public sources.
2. **Processes** that data using AI/LLMs to extract structured knowledge.
3. **Stores** the results in a way that allows for easy querying and analysis.
4. **Visualizes** the output through a secure user interface.

## Requirements

### Part 1: Data Collection

Collect content related to global markets, commodities (e.g., energy, agriculture), or geopolitics. 

- **Multi-Source**: Use at least two different sources (e.g., APIs, RSS feeds, or web scrapers).
- **Normalization**: Standardize the data into a common schema (source, title, content, timestamps, etc.).
- **Robustness**: Handle failures such as network timeouts or missing fields.

### Part 2: AI Processing

Process the collected content using an LLM to generate structured information.

- **Extraction**: Identify summaries, topics/labels, and sentiment/signals.
- **Fail-Safe**: Provide a way to run or test the pipeline even if external API limits are hit (mocks/stubs are acceptable but should be documented).
- **Structured Output**: Ensure the output is programmatically parseable.

### Part 3: Storage

Store the processed outputs in a clean, local database or structured file format (e.g., SQLite, Parquet, CSV).

### Part 4: Secure Interface

Build a UI that allows a user to:

- **Trigger Actions**: Manually start ingestion or processing.
- **Explore**: Search, filter, and inspect the results.
- **Visualize**: Provide at least one chart showing trends or distributions (e.g., sentiment over time, topic frequency).
- **🔐 Secure Access**: The dashboard MUST be gated by a login screen (credentials can be managed via environment variables).

> [!NOTE]
> You are free to choose your own stack (e.g., Streamlit, React, FastAPI, etc.). The focus is on the architecture, reliability, and usability of the pipeline.

## Deliverables

1. **Codebase**: A well-structured repository implementing the pipeline. We have provided professional skeletons (`collection.py`, `processing.py`, `interface.py`) to serve as a starting point, but you are free to rename, restructure, or use different technologies as you see fit.
2. **Deployment**: Configuration (e.g., Docker) that allows us to run your solution with a single command.
3. **Documentation**: A `README.md` explaining your architectural choices, assumptions, and how you would scale this if it were a production system.

## Evaluation Criteria

- **Clarity & Structure**: How easy is it to follow your logic?
- **Pragmatism**: Did you make sensible engineering trade-offs?
- **Resilience**: How does the system handle the unpredictability of the web and AI?
- **UX**: Is the interface intuitive and useful for an analyst?
