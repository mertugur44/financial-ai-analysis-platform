# AI-Powered Financial Analysis Platform

**AI-Powered Financial Analysis Platform** is a Software Engineering capstone project that combines **financial data visualization, technical analysis, AI-assisted natural language interaction, portfolio management, trade journaling, and social sharing** within a single platform.

The platform is designed to make financial analysis more **accessible, educational, and user-friendly**, particularly for beginner users.

🌐 **Live Demo:** [kriptotufan.com](https://kriptotufan.com/)

## Core Modules

| Module | Description |
| --- | --- |
| Home | Provides quick access to the platform's main features and modules |
| Market | Displays financial assets, charts, and technical analysis tools |
| FinansAI | Turkish AI-powered question-and-answer system focused on finance and cryptocurrency |
| Forum | Social area where users can share financial analyses and interact with other users |
| Portfolio | Allows users to manage financial assets and watchlists |
| Trade Journal | Records completed trades and analysis history |

## AI Module

The AI component is based on **Qwen2.5-0.5B-Instruct**.

The base model was adapted to the Turkish finance and cryptocurrency domain using **LoRA / QLoRA fine-tuning** and integrated into the platform through a **FastAPI** service.

The system supports two main AI interaction modes:

| Mode | Description |
| --- | --- |
| FinansAI Chat | Provides Turkish question-and-answer support for finance and cryptocurrency concepts |
| Natural Language Commands | Converts commands such as `"Add RSI to the BTC chart"` into chart and technical analysis actions |

The natural language command system uses a rule-based parser to interpret user requests and map them to supported platform actions.

## Model Fine-Tuning

The custom LLM adapter was trained with the following configuration:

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

Only approximately **1.75% of the model parameters** were trained, and the resulting output was saved as a LoRA adapter.

## FinansAI Fine-Tuning Dataset

A custom dataset containing **1,106 training examples** was prepared to adapt FinansAI to the Turkish finance and cryptocurrency domain.

The dataset includes finance- and cryptocurrency-related question-and-answer examples as well as instruction samples designed to guide the model toward specific behavior, including:

- Remaining within the finance and cryptocurrency domain
- Highlighting financial risks
- Avoiding definitive investment advice
- Producing clear and explanatory responses in Turkish

📄 [View the FinansAI Fine-Tuning Dataset](./train.jsonl)

## System Architecture

The platform was developed using a modular and layered architecture.

```text
User Interface
      ↓
   REST API
      ↓
Application Services
      ↓
Data Layer / External Services
```

Financial data, user management, AI functionality, technical analysis, forum features, portfolio management, and trade journaling are handled as separate functional modules.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React.js, HTML, CSS, JavaScript |
| Backend & API | Spring Boot, PHP, REST API |
| AI & NLP | Python, FastAPI, Qwen2.5-0.5B-Instruct, LoRA, QLoRA |
| Database | Microsoft SQL Server |
| Financial Data | Binance API |
| API Development & Testing | Postman, Swagger |
| Model Training | Google Colab |

## Technical Analysis

The platform provides near real-time financial market data and supports multiple technical analysis operations.

The main technical indicators implemented in the project include:

- RSI
- EMA
- MACD
- Bollinger Bands

These tools can be accessed directly through the chart interface and through supported natural language commands.

## User Research

A **150-participant persona study** was conducted to better understand user expectations and improve the platform's user experience.

| User Profile | Participants |
| --- | ---: |
| AI-Oriented Users | **51** |
| Simple / Technical Users | **42** |
| Pro / Analytical Users | **33** |
| Social / Community-Oriented Users | **24** |

The findings were used to guide design decisions related to the interface, FinansAI accessibility, and social features.

## Testing Process

The platform's main user flows and modules were evaluated through **17 test scenarios**.

| Testing Area | Examples |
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
| End-to-End Flow | Interactions between multiple platform modules |

The testing process used **Postman, Swagger, and manual test scenarios**.

## Project Report

The final project report contains detailed information about the system architecture, development process, database structure, AI model, user research, testing process, and project results.

📄 [View the Final Project Report](./FINANCIAL_AI_PLATFORM_FINAL_REPORT.pdf)

## Project Posters

The vertical and horizontal posters prepared for the capstone project are available below:

📑 [View the Vertical Project Poster](./FINANCIAL_AI_PLATFORM_POSTER_VERTICAL.pdf)

📑 [View the Horizontal Project Poster](./FINANCIAL_AI_PLATFORM_POSTER_HORIZONTAL.pdf)

> **Note:** The posters were prepared as presentation-oriented summary materials. The final project report should be considered the primary source for the most detailed and up-to-date technical information.

## About This Repository

This repository was created to provide access to the project's **live demonstration and academic/technical documentation** in one place.

The application source code is not published in this repository. The working version of the platform can be accessed through the live demo.

🌐 [View the Live Platform](https://kriptotufan.com/)

## Project Team

- Mert Uğur
- Furkan Tufan
- Sudenaz Özel
