# Chat-with-SQL-Database
🤖 SQL-Mind: Natural Language to SQL Chatbot An AI-powered interface that allows users to interact with SQL databases using plain English. This project leverages Generative AI and Large Language Models (LLMs) to bridge the gap between non-technical users and structured data.


🌟 Features

  1- Natural Language Querying: Convert questions like "Who are our top 5 customers?" into executable SQL queries.

  2- Context-Aware Chat: Maintains conversation history to handle follow-up questions (e.g., "What about last month?").

  3- Schema Safety: Only exposes relevant metadata to the LLM; keeps actual data private until execution.

  4- Interactive UI: Built with Streamlit for a seamless, real-time chat experience.

  5- Multi-Engine Support: Compatible with SQLite and MySQL.

🏗️ Technical Architecture

  1- The system follows an Agentic SQL RAG (Retrieval-Augmented Generation) workflow:

  2- Schema Retrieval: Extracts table schemas and column descriptions.

  3- SQL Generation: Passes the schema and user question to an LLM to write the query.

  4- Execution: Runs the SQL query on the connected database.

  5- Answer Synthesis: Translates raw database rows back into a natural language response.
