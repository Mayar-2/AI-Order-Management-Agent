# AI Order Management Agent

## Project Overview

An intelligent, tool-enabled AI agent built using n8n and Google Gemini to retrieve, filter, analyze, and summarize order data through natural language interactions.

The project demonstrates practical Agentic AI concepts, including intelligent tool selection, dynamic tool parameters, conversational memory, prompt engineering, and structured data integration.

## Key Features

- LLM integration using Google Gemini
- Intelligent tool selection and tool calling
- Dynamic tool parameters using `$fromAI`
- Conversational memory and context awareness
- Structured database integration
- Dynamic order filtering and retrieval
- Numerical reasoning and data analysis
- Selective data retrieval for token efficiency
- Hallucination mitigation and read-only guardrails
- Multilingual support (English and Arabic)

## System Architecture

```mermaid
flowchart TD
    A[Chat Trigger] --> B[AI Agent]
    C[Google Gemini Chat Model] -.-> B
    D[Simple Memory] -.-> B
    B --> E[GetOrders Tool]
    B --> F[SearchOrders Tool]
    E --> G[(Orders Data Table)]
    F --> G
```

## Intelligent Tool Selection

The agent dynamically selects the appropriate tool based on the user's request.

| Tool | Purpose |
|---|---|
| GetOrders | Retrieves all orders for general queries and aggregate analysis. |
| SearchOrders | Retrieves orders matching a specific status using dynamic AI-generated parameters. |

## Efficiency Optimization

Instead of retrieving the entire dataset for every query, the agent uses selective data retrieval for status-specific requests.

This approach reduces unnecessary data transfer and is designed to minimize LLM context consumption.

## Testing and Evaluation

The agent was manually tested across multiple scenarios:

- Order retrieval and counting
- Status-based filtering
- Numerical calculations
- Intelligent tool selection
- Conversational memory
- Nonexistent order handling
- Unauthorized modification requests
- Multilingual interactions

## Example Queries

- How many orders are there?
- Show me all processing orders.
- What is the most expensive order?
- What is its status?
- What is the total price of all orders?
- How many orders have booked status?

## Technologies Used

- n8n
- Google Gemini
- Large Language Models (LLMs)
- Agentic AI
- Docker
- n8n Data Tables
- JSON
- Prompt Engineering

## How to Run

1. Install and run n8n locally using Docker.
2. Import `ai_order_management_agent.json` into n8n.
3. Configure your own Google Gemini API credentials.
4. Create an Orders Data Table with the required columns and sample records.
5. Reconnect the GetOrders and SearchOrders tools to your local data table.
6. Select an available Gemini model.
7. Open the chat interface and start interacting with the agent.

## Security

The agent uses read-only data retrieval tools. API credentials must be configured locally and should never be committed to GitHub.

## Future Improvements

- Advanced database filtering
- Automated agent evaluation
- Quantitative token and latency benchmarking
- Integration with external databases and APIs

## Author
## Workflow Architecture

The AI agent integrates Google Gemini, conversational memory, and dynamic tool calling to retrieve and filter structured order data.

![Workflow Architecture](architecture.png)

## Live Demonstration

The agent successfully retrieves and filters orders through natural language queries.

- Total orders: 30
- Processing orders: 14
- Booked orders: 16

![Agent Demo](demo.png)
## Author


Mayar Bani Yaseen

AI Engineering | Agentic AI | Deep Learning | MLOps

