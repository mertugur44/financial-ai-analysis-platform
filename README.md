# AI-Powered Financial Analysis Platform

**AI-Powered Financial Analysis Platform** combines financial data visualization, technical analysis, AI-assisted natural language interaction, portfolio management, trade journaling, and social sharing within a single platform.

The platform aims to make financial analysis more accessible, educational, and user-friendly by integrating financial analysis tools with a domain-specific AI assistant.

**Live Demo:** [kriptotufan.com](https://kriptotufan.com/)

## Core Modules

| Module | Description |
| --- | --- |
| Home | Quick access to the platform's main features and modules |
| Market | Financial assets, market charts, and technical analysis tools |
| FinansAI | Turkish AI-powered question-and-answer system focused on finance and cryptocurrency |
| Forum | Financial analysis sharing and user interaction |
| Portfolio | Financial asset management and watchlists |
| Trade Journal | Trade records and analysis history |

## AI Module

The AI component is based on **Qwen2.5-0.5B-Instruct**, adapted to the Turkish finance and cryptocurrency domain using **LoRA / QLoRA fine-tuning** and integrated into the platform through a FastAPI service.

The platform supports two AI interaction modes:

| Mode | Description |
| --- | --- |
| FinansAI Chat | Answers Turkish questions related to finance and cryptocurrency |
| Natural Language Commands | Converts user requests into chart and technical analysis actions |

The natural language command system uses a rule-based parser to interpret requests and map them to supported platform actions.

For example:

```text
Add RSI to the BTC chart
```

The command is interpreted and converted into the corresponding technical analysis action on the chart interface.

## Model Fine-Tuning

The custom LLM adapter was trained using the following configuration:

| Parameter | Value |
| --- | --- |
| Base Model | Qwen2.5-0.5B-Instruct |
| Fine-Tuning Method | LoRA / 4-bit QLoRA |
| Training Environment | Google Colab T4 GPU |
| Training Samples | 1,106 |
| Validation Samples | 96 |
| Data Format | ChatML |
| Epochs | 4 |
| Learning Rate | `2e-4` |
| LoRA Rank | `16` |
| LoRA Alpha | `32` |
| LoRA Dropout | `0.05` |
| Trainable Parameters | Approximately 1.75% |

The resulting model adapter was saved in LoRA format for integration into the AI service.

## FinansAI Fine-Tuning Dataset

A custom dataset containing **1,106 training examples** was prepared to adapt FinansAI to the Turkish finance and cryptocurrency domain.

The dataset includes domain-specific question-and-answer examples and instruction samples covering:

- Finance and cryptocurrency concepts
- Financial risk awareness
- Responsible financial information
- Clear and explanatory responses in Turkish
- Domain-specific response behavior

[View the FinansAI Fine-Tuning Dataset](./train.jsonl)

## System Architecture

The platform follows a modular and layered architecture.

```text
User Interface
      ↓
   REST API
      ↓
Application Services
      ↓
Data Layer / External Services
```

Financial data, user management, AI functionality, technical analysis, forum features, portfolio management, and trade journaling are organized as separate functional modules.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend and API | Spring Boot, PHP, REST API |
| AI and NLP | Python, FastAPI, Qwen2.5-0.5B-Instruct |
| Model Fine-Tuning | LoRA, QLoRA |
| Database | Microsoft SQL Server |
| Financial Data | Binance API |
| API Development and Testing | Postman, Swagger |
| Model Training | Google Colab |

## Technical Analysis

The platform provides near real-time financial market data and interactive technical analysis tools.

Implemented technical indicators include:

- Relative Strength Index (RSI)
- Exponential Moving Average (EMA)
- Moving Average Convergence Divergence (MACD)
- Bollinger Bands

These indicators can be accessed through the chart interface and supported natural language commands.

## User Research

A persona study involving **150 participants** was conducted to identify user expectations and guide the platform's user experience design.

| User Profile | Participants |
| --- | ---: |
| AI-Oriented Users | 51 |
| Simple / Technical Users | 42 |
| Pro / Analytical Users | 33 |
| Social / Community-Oriented Users | 24 |
| Total | **150** |

The findings informed interface design, FinansAI accessibility, technical analysis features, and social interaction capabilities.

## Testing and Quality Assurance

The platform's main modules and user workflows were evaluated through **17 test scenarios**.

| Testing Area | Scope |
| --- | --- |
| Authentication | User registration and login |
| AI Interaction | FinansAI message and response flow |
| Natural Language Processing | Command interpretation and execution |
| Market Data | Binance market data integration |
| Charting | Time interval selection and visualization |
| Technical Analysis | Technical indicator behavior |
| Social Features | Forum post creation |
| API Validation | Endpoint behavior and responses |
| Error Handling | Invalid input and failure scenarios |
| End-to-End Flow | Interactions between platform modules |

The testing process included manual test scenarios, API testing with Postman, and endpoint validation through Swagger.

## Project Documentation

| Resource | Description |
| --- | --- |
| [Final Project Report](./FINANCIAL_AI_PLATFORM_FINAL_REPORT.pdf) | System architecture, development process, database structure, AI model, user research, and testing results |
| [Vertical Project Poster](./FINANCIAL_AI_PLATFORM_POSTER_VERTICAL.pdf) | Project overview and key features |
| [Horizontal Project Poster](./FINANCIAL_AI_PLATFORM_POSTER_HORIZONTAL.pdf) | System overview and technical highlights |
| [FinansAI Dataset](./train.jsonl) | Domain-specific LLM fine-tuning dataset |

## About This Repository

This repository provides access to the platform's live demonstration, academic and technical documentation, and FinansAI fine-tuning dataset.

## Project Team

- Mert Uğur
- Furkan Tufan
- Sudenaz Özel
