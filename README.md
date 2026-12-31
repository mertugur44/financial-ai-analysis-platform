
# AI-Powered Financial Analysis Platform

Financial AI is a full-stack financial analysis platform developed as a Software Engineering graduation project, combining near real-time cryptocurrency market data, interactive technical analysis, AI-assisted natural language interaction, portfolio management and trade journaling.

The platform integrates a domain-specific Turkish language model, FinansAI, with financial analysis tools to make market information more accessible, educational and interactive.

**Live Demo:** [kriptotufan.com](https://kriptotufan.com/)

## Application Preview

### Market Overview

![Cryptocurrency Market Overview](docs/screenshots/market-overview.jpeg)

### Interactive Chart Analysis

![Interactive Candlestick Chart](docs/screenshots/chart-analysis1.png)

### Technical Indicators & Fibonacci Analysis

| Asset Details & Fibonacci Levels | Oscillators & Moving Averages |
| :---: | :---: |
| ![Asset Details](docs/screenshots/asset-details.png) | ![Technical Indicators](docs/screenshots/technical-indicators.png) |

### Portfolio Management

![Portfolio Management](docs/screenshots/portfolio.jpeg)

### Trading Journal

![Trading Journal](docs/screenshots/trade-journal.jpeg)

The market overview, portfolio and trading journal images are illustrative interface previews. Displayed financial values should not be interpreted as actual investment results.

## Key Features

| Feature | Description |
| --- | --- |
| Market Data | Near real-time cryptocurrency prices, trading volumes and market movements through the Binance API |
| Interactive Charts | Candlestick charts, configurable time intervals and technical analysis tools |
| Technical Analysis | Oscillators, moving averages, Fibonacci levels and combined technical signals |
| FinansAI | Domain-specific Turkish AI assistant for finance and cryptocurrency questions |
| Natural Language Commands | Converts natural language requests into supported chart and indicator actions |
| Portfolio Management | Asset tracking, portfolio valuation and profit/loss monitoring |
| Trading Journal | Trade records, long/short positions and performance tracking |
| Community Forum | Financial analysis sharing and social interaction |
| User Management | User registration, authentication and personal profiles |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | React.js, JavaScript, HTML, CSS |
| Backend | Java, Spring Boot, PHP |
| API | REST API, FastAPI |
| Database | Microsoft SQL Server |
| Artificial Intelligence | Python, Qwen2.5-0.5B-Instruct |
| Natural Language Processing | Domain-Specific LLM, Rule-Based Command Parsing |
| Model Fine-Tuning | LoRA, 4-bit QLoRA |
| Financial Data Integration | Binance API |
| Model Training | Google Colab, NVIDIA T4 GPU |
| API Documentation & Testing | Swagger, Postman |

## System Architecture

The platform follows a modular and layered architecture, separating the user interface, application services, financial data integration and AI functionality.

```mermaid
flowchart TD
    User["Platform Users"] --> Frontend["React.js Web Interface"]

    Frontend --> API["Application API Layer"]

    API --> Backend["Spring Boot / PHP Backend"]
    API --> AI["FastAPI AI Service"]

    Backend --> Market["Market Data & Technical Analysis"]
    Backend --> Portfolio["Portfolio & Trading Journal"]
    Backend --> Community["Forum & User Management"]

    Market --> Binance["Binance API"]
    Portfolio --> DB[("Microsoft SQL Server")]
    Community --> DB

    AI --> Model["FinansAI - Fine-Tuned Qwen2.5"]
    AI --> Parser["Rule-Based Command Parser"]

    Parser --> Actions["Supported Chart Actions"]
    Actions --> Frontend
```

Application services handle financial data, user management, portfolio records, trading history and community functionality.

The AI service provides domain-specific question answering and natural language interaction with supported technical analysis tools.

## Technical Analysis

The platform combines market data visualization with technical indicators across multiple chart intervals.

| Indicator Category | Indicators |
| --- | --- |
| Momentum & Oscillators | RSI, MACD, CCI, MFI |
| Moving Averages | EMA, SMA |
| Volatility Analysis | Bollinger Bands |
| Support & Resistance | Fibonacci Retracement |
| Market Activity | Trading Volume |
| Technical Signals | Combined indicator-based technical summaries |

Users can explore market movements through interactive charts, examine indicator values and compare technical signals across different time intervals.

Technical signals are intended for informational and educational purposes rather than guaranteed price predictions.

## FinansAI — Domain-Specific AI Assistant

FinansAI is based on Qwen2.5-0.5B-Instruct, adapted to the Turkish finance and cryptocurrency domain through parameter-efficient fine-tuning.

The AI component is integrated into the platform through a Python-based FastAPI service.

### AI Interaction Modes

| Mode | Description |
| --- | --- |
| FinansAI Chat | Provides Turkish explanations of financial and cryptocurrency concepts |
| Natural Language Commands | Interprets user requests and maps them to supported chart actions |

The platform separates language model-based question answering from rule-based command interpretation.

### AI Interaction Architecture

```mermaid
flowchart TD
    Input["Natural Language User Input"] --> Interaction["AI Interaction Layer"]

    Interaction --> Chat["Financial Question"]
    Interaction --> Command["Chart Command"]

    Chat --> FastAPI["FastAPI Service"]
    FastAPI --> Model["Qwen2.5 + LoRA Adapter"]
    Model --> Response["Turkish Financial Explanation"]

    Command --> Parser["Rule-Based Command Parser"]
    Parser --> Action["Supported Chart Action"]
    Action --> Chart["Interactive Chart Interface"]
```

### Natural Language Command Example

```text
BTC grafiğine RSI ekle.
```

The command parser interprets the request and maps it to the corresponding supported technical analysis action on the chart interface.

This approach combines domain-specific language model interaction with structured application commands.

## Model Fine-Tuning

The base language model was adapted using Low-Rank Adaptation (LoRA) and 4-bit quantization through QLoRA.

This approach reduces the number of trainable parameters and enables domain adaptation using limited GPU resources.

| Training Parameter | Configuration |
| --- | --- |
| Base Model | Qwen2.5-0.5B-Instruct |
| Fine-Tuning Method | LoRA / 4-bit QLoRA |
| Training Environment | Google Colab |
| GPU | NVIDIA T4 |
| Training Samples | 1,106 |
| Validation Samples | 96 |
| Dataset Format | ChatML |
| Training Epochs | 4 |
| Learning Rate | 2e-4 |
| LoRA Rank | 16 |
| LoRA Alpha | 32 |
| LoRA Dropout | 0.05 |
| Trainable Parameters | Approximately 1.75% |

The resulting model adapter was saved in LoRA format for integration into the AI service.

### Fine-Tuning Pipeline

```mermaid
flowchart LR
    Dataset["Turkish Financial Dataset"] --> Format["ChatML Formatting"]
    Format --> Training["QLoRA Fine-Tuning"]

    Base["Qwen2.5-0.5B-Instruct"] --> Training

    Training --> Adapter["Trained LoRA Adapter"]
    Adapter --> Service["FastAPI AI Service"]
    Service --> FinansAI["FinansAI"]
```

## FinansAI Training Dataset

A custom dataset containing 1,106 training examples was prepared to adapt the language model to Turkish financial terminology and domain-specific response behavior.

The dataset covers:

- Financial and cryptocurrency concepts.
- Technical analysis terminology.
- Financial risk awareness.
- Responsible financial information.
- Turkish question-and-answer interactions.
- Domain-specific instruction-following behavior.

[Explore the FinansAI Fine-Tuning Dataset](train.jsonl)

## Portfolio & Trading Journal

The platform provides dedicated modules for managing financial asset records and monitoring trading activity.

| Module | Capabilities |
| --- | --- |
| Portfolio | Asset records, quantity tracking, acquisition costs, market valuation and profit/loss calculations |
| Trading Journal | Long/short trade records, entry and exit information, leverage and performance summaries |
| Market Integration | Cryptocurrency market data used within financial analysis workflows |
| Community | Sharing financial analysis and interacting with other platform users |

These modules bring financial analysis, asset monitoring and trading records together within a single interface.

## User Research & Product Design

A persona-based user research study involving 150 participants was conducted to identify user expectations and guide the platform's functionality and interface design.

| User Persona | Participants | Distribution |
| --- | ---: | ---: |
| AI-Oriented Users | 51 | 34% |
| Simple / Technical Users | 42 | 28% |
| Pro / Analytical Users | 33 | 22% |
| Social / Community-Oriented Users | 24 | 16% |
| **Total** | **150** | **100%** |

The findings informed the design of FinansAI, technical analysis tools, interface accessibility and community features.

The platform was designed to accommodate different levels of financial knowledge and different user interaction preferences.

## Testing & Quality Assurance

The platform's core modules and user workflows were evaluated through 17 documented test scenarios.

| Testing Area | Scope |
| --- | --- |
| Authentication | User registration and login |
| AI Interaction | FinansAI question-and-answer workflows |
| Natural Language Processing | Command interpretation and chart actions |
| Market Data Integration | Binance API integration and financial data retrieval |
| Chart Visualization | Time interval selection and chart behavior |
| Technical Analysis | Technical indicator functionality |
| Community Features | Forum post creation and interaction |
| API Validation | Endpoint behavior and response validation |
| Error Handling | Invalid input and failure scenarios |
| End-to-End Workflows | Interactions between platform modules |

The testing process included manual functional testing, API testing with Postman and endpoint validation through Swagger.

## Project Highlights

| Area | Result |
| --- | --- |
| User Research | 150 participants across four user personas |
| AI Training Dataset | 1,106 training examples and 96 validation examples |
| Parameter-Efficient Fine-Tuning | Approximately 1.75% trainable parameters |
| Model Training | Four epochs using an NVIDIA T4 GPU |
| Quality Assurance | 17 documented test scenarios |

## Project Documentation

| Resource | Description |
| --- | --- |
| [Final Project Report](FINANCIAL_AI_PLATFORM_FINAL_REPORT.pdf) | System architecture, development process, database design, AI model, user research and testing |
| [Horizontal Project Poster](FINANCIAL_AI_PLATFORM_POSTER_HORIZONTAL.pdf) | Academic project overview and technical highlights |
| [Vertical Project Poster](FINANCIAL_AI_PLATFORM_POSTER_VERTICAL.pdf) | Platform features and academic presentation |
| [FinansAI Training Dataset](train.jsonl) | Turkish financial domain fine-tuning dataset |

## About This Repository

This repository serves as the public portfolio and academic documentation of the Financial AI Analysis Platform.

It includes the live demonstration link, application previews, academic project report, presentation posters and the FinansAI training dataset.

The application source code is not included in this repository.

## Disclaimer

The platform was developed for academic, informational and educational purposes.

Financial information, technical indicators and AI-generated responses do not constitute investment advice or guarantee future market performance.

## Project Team

- [Mert Uğur](https://github.com/mertugur44)
- Furkan Tufan
- Sudenaz Özel
