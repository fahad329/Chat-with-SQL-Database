# Chat-with-SQL-Database
🤖 SQL-Mind: Natural Language to SQL Chatbot An AI-powered interface that allows users to interact with SQL databases using plain English. This project leverages Generative AI and Large Language Models (LLMs) to bridge the gap between non-technical users and structured data.

🌟 Features
Natural Language Querying: Convert questions like "Who are our top 5 customers?" into executable SQL queries.

Context-Aware Chat: Maintains conversation history to handle follow-up questions (e.g., "What about last month?").

Schema Safety: Only exposes relevant metadata to the LLM; keeps actual data private until execution.

Interactive UI: Built with Streamlit for a seamless, real-time chat experience.

Multi-Engine Support: Compatible with SQLite and MySQL.

🏗️ Technical Architecture
The system follows an Agentic SQL RAG (Retrieval-Augmented Generation) workflow:

Schema Retrieval: Extracts table schemas and column descriptions.

SQL Generation: Passes the schema and user question to an LLM to write the query.

Execution: Runs the SQL query on the connected database.

Answer Synthesis: Translates raw database rows back into a natural language response.
