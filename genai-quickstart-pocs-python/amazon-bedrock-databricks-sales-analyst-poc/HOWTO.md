# Amazon Bedrock & Databricks Sales Analyst POC

## Overview

This POC demonstrates how to use Amazon Bedrock and Generative AI to create an intelligent sales data analyst that converts natural language questions into SQL queries against Databricks. The solution includes automated Databricks setup, intelligent context retrieval, and comprehensive business insights.

## Architecture

The solution uses:
- **Amazon Bedrock** for natural language processing and SQL generation
- **Databricks** as the data platform with Delta Lake
- **FAISS** for semantic search and context retrieval
- **LangGraph** for workflow orchestration
- **Streamlit** for the web interface

## Prerequisites

- AWS CLI configured with Bedrock access
- Python 3.8+
- Databricks account with workspace creation permissions
- AWS account with appropriate IAM permissions

## Setup Instructions

1. **Clone and Navigate**:
   ```bash
   git clone <repository-url>
   cd amazon-bedrock-databricks-sales-analyst-poc
   ```

2. **Install Dependencies**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Configure Credentials**:
   Edit the `.env` file with your credentials:
   ```bash
   # AWS Configuration
   AWS_REGION=us-east-1
   AWS_ACCESS_KEY_ID=your_access_key
   AWS_SECRET_ACCESS_KEY=your_secret_key

   # Databricks Configuration
   DATABRICKS_HOST=https://dbc-xxxxxxxx-xxxx.cloud.databricks.com
   DATABRICKS_TOKEN=your_databricks_token
   DATABRICKS_CATALOG=workspace
   DATABRICKS_SCHEMA=northwind
   ```

4. **Run the Application**:
   ```bash
   streamlit run app.py
   ```

## Features

- **Natural Language Queries**: Ask questions in plain English
- **Automated Setup**: Creates Databricks workspace and loads sample data
- **Intelligent SQL Generation**: Context-aware query creation
- **Business Insights**: AI-powered analysis of results
- **Error Recovery**: Handles and recovers from query errors

## Sample Questions

- "What are the top 5 customers by order value?"
- "Show me sales trends by month"
- "Which products are most popular?"
- "What's the customer distribution by country?"

## Cleanup

To avoid ongoing costs:
```bash
python cleanup.py
```

This removes all demo resources while preserving your default Databricks warehouse.